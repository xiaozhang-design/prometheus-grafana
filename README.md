# 安装Prometheus+grafana

```shell
wget https://github.com/prometheus/prometheus/releases/download/v3.5.0/prometheus-3.5.0.linux-amd64.tar.gz

tar xf prometheus-3.5.0.linux-amd64.tar.gz -C /usr/local/

cd /usr/local/

mv prometheus-3.5.0.linux-amd64 prometheus

cd prometheus/

# 使用 nohup 命令后台运行 Prometheus：
nohup ./prometheus --config.file="prometheus.yml" &

# 访问 http://<服务器IP>:9090

# 创建server服务
vim /etc/systemd/system/prometheus.service
------------------------------------------------------
[Unit]
Description=Prometheus Monitoring System
After=network.target
 
[Service]
ExecStart=/usr/local/prometheus/prometheus --config.file=/usr/local/prometheus/prometheus.yml
Restart=on-failure
 
[Install]
WantedBy=multi-user.target
--------------------------------------------------------
systemctl daemon-reload
systemctl enable prometheus
systemctl start prometheus

# 搭建Grafana
yum install https://dl.grafana.com/oss/release/grafana-10.2.2-1.x86_64.rpm
systemctl start grafana-server

账号 admin
密码 admin
```



# 监控节点

现在有两台虚拟机 192.168.48.140 装了 Prometheus和grafana 如何监控 192.168.48.141的信息

要监控 `192.168.48.141` 这台虚拟机，需在目标主机上安装 **node_exporter** 并配置 Prometheus 采集，步骤如下：

### 步骤 1：在 `192.168.48.141` 上安装 node_exporter

node_exporter 是 Prometheus 官方提供的主机监控采集器，用于采集 CPU、内存、磁盘、网络等系统指标。

1. **下载并解压 node_exporter**

   登录 `192.168.48.141`，执行命令：

   ```bash
   wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
   tar -zxvf node_exporter-1.6.1.linux-amd64.tar.gz
   mv node_exporter-1.6.1.linux-amd64 /usr/local/node_exporter
   ```

2. **创建服务并启动**

   为 node_exporter 创建 systemd 服务，确保开机自启：

   ```bash
   cat > /etc/systemd/system/node_exporter.service << EOF
   [Unit]
   Description=Node Exporter
   After=network.target
   
   [Service]
   User=root
   ExecStart=/usr/local/node_exporter/node_exporter
   Restart=on-failure
   
   [Install]
   WantedBy=multi-user.target
   EOF
   ```

   启动并设置开机自启：

   ```bash
   systemctl daemon-reload
   systemctl start node_exporter
   systemctl enable node_exporter
   ```

3. **验证 node_exporter 运行**

   访问 `http://192.168.48.141:9100/metrics`，若能看到指标数据，说明安装成功。

### 步骤 2：在 Prometheus 服务器（`192.168.48.140`）上配置采集任务

修改 Prometheus 配置文件 `prometheus.yml`，添加对 `192.168.48.141` 的采集规则。

1. **编辑配置文件**

   执行命令：

   ```bash
   vi /usr/local/prometheus/prometheus.yml
   ```

   在 `scrape_configs` 中添加以下内容：

   ```yaml
   scrape_configs:
     - job_name: 'node_141'
       static_configs:
         - targets: ['192.168.48.141:9100']  # node_exporter 默认端口为 9100
   ```

   变成这样

   ```yaml
   global:
     scrape_interval: 15s
     evaluation_interval: 15s
   
   alerting:
     alertmanagers:
       - static_configs:
           - targets: []  # 若未部署 Alertmanager，留空即可
   
   rule_files: []  # 若未配置告警规则，留空即可
   
   scrape_configs:
     # 监控自身（Prometheus 服务）
     - job_name: 'prometheus'
       static_configs:
         - targets: ["localhost:9090"]
           labels:
             app: "prometheus"
   
     # 监控 192.168.48.141 的 node_exporter
     - job_name: 'node_141'
       static_configs:
         - targets: ['192.168.48.141:9100']
   ```

2. **重启 Prometheus 使配置生效**

   ```bash
   # 如果是用nohup 启动的 记得杀死进程
   # 查找Prometheus进程ID
   pgrep prometheus
   # 发送SIGHUP信号重载配置
   kill -9 <prometheus_pid>
   systemctl restart prometheus  # 若已配置 systemd 服务
   # 若未配置服务，直接重启 Prometheus 进程：
   # pkill prometheus && /usr/local/prometheus/prometheus --config.file=/usr/local/prometheus/prometheus.yml
   ```

3. **验证采集状态**

   访问 Prometheus 控制台 `http://192.168.48.140:9090`，点击 **Status → Targets**，查看 `node_141` 任务的 **State** 是否为 `UP`。

### 步骤 3：在 Grafana 中查看 `192.168.48.141` 的监控数据

通过导入主机监控仪表盘，可视化展示 `192.168.48.141` 的指标。

1. **导入官方主机监控仪表盘**

   登录 Grafana（`http://192.168.48.140:3000`），点击 **Dashboards → New → Import**，输入仪表盘 ID `1860`（Prometheus 官方主机监控仪表盘），选择 Prometheus 数据源后点击 **Import**。

2. **选择目标主机**

   在导入的仪表盘中，通过变量选择 `192.168.48.141`，即可查看该主机的 CPU、内存、磁盘、网络等监控图表。

完成以上步骤后，你就可以在 Grafana 中实时监控 `192.168.48.141` 的系统状态了。如果需要监控更多主机，只需重复步骤 1 和 2，为每台主机配置独立的采集任务即可。



# grafana使用教程

我现在已经监控到了141的数据了 怎么在grafana中配置看板

要在 Grafana 中配置监控 `192.168.48.141` 的看板，可按照以下步骤操作：

### 步骤 1：导入官方主机监控仪表盘

Grafana 社区提供了成熟的主机监控仪表盘（适用于 `node_exporter` 采集的指标），直接导入即可快速生成看板。

1. 登录 Grafana（`http://192.168.48.140:3000`）。
2. 点击左侧菜单 **Dashboards → New → Import**。
3. 在 “Import via [grafana.com](https://grafana.com/)” 输入框中，输入官方仪表盘 ID **1860**（这是最常用的主机监控仪表盘），点击 **Load**。
4. 在导入页面的 **Data source** 下拉框中，选择已配置的 Prometheus 数据源，点击 **Import**。

### 步骤 2：选择监控目标

导入仪表盘后，在仪表盘顶部的变量选择器中，找到 “Instance” 或 “Host” 变量，选择 `192.168.48.141:9100`，即可查看该主机的 CPU、内存、磁盘、网络等监控图表。

### 步骤 3：自定义看板（可选）

若需调整图表样式、添加新指标或修改布局，可进行如下操作：

1. 点击图表右上角的 **Edit** 按钮，进入编辑模式。
2. 在 “Metrics” 标签页中，修改 PromQL 查询语句（例如，调整 CPU 使用率的计算方式）。
3. 在 “Visualization” 标签页中，调整图表类型（如折线图、柱状图）、颜色、图例等样式。
4. 点击 **Save** 保存自定义配置。

通过以上步骤，你就能在 Grafana 中快速搭建并自定义 `192.168.48.141` 的监控看板了。

编辑分享

Grafana中导入官方仪表盘时报错怎么办？

如何在Grafana中添加新的监控指标？

怎样调整Grafana中图表的布局？

# 如何增加告警

要在 Prometheus + Grafana 中增加告警，需分**Prometheus 配置告警规则**和**Alertmanager 接收与处理告警**两步完成。以下是详细步骤：

### 步骤 1：配置 Prometheus 告警规则

Prometheus 通过**告警规则文件**定义告警条件，当指标满足条件时触发告警。

#### 1. 创建告警规则文件

在 Prometheus 服务器（`192.168.48.140`）上，创建告警规则文件（如 `alert_rules.yml`）：

```bash
vim /usr/local/prometheus/alert_rules.yml
```

添加示例告警规则（以 “主机内存使用率超过 80%” 为例）：

```yaml
groups:
- name: node_alerts
  rules:
  - alert: HighMemoryUsage
    expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100 > 80
    for: 1m  # 持续1分钟满足条件才触发告警
    labels:
      severity: critical
    annotations:
      summary: "主机内存使用率过高 ({{ $labels.instance }})"
      description: "内存使用率已超过 80%，当前值: {{ $value | humanizePercentage }}"
```

- `expr`：PromQL 查询，定义告警触发条件。
- `for`：持续时间，避免瞬时波动误报。
- `labels`：告警标签（如严重程度）。
- `annotations`：告警描述（可包含动态变量）。

#### 2. 配置 Prometheus 加载告警规则

编辑 Prometheus 主配置文件 `prometheus.yml`，指定告警规则文件路径：

```yaml
rule_files:
  - "alert_rules.yml"  # 若文件在 Prometheus 根目录，直接写文件名；否则写绝对路径
```

#### 3. 重启 Prometheus 使配置生效

```bash
systemctl restart prometheus
```

#### 4. 验证告警规则

访问 Prometheus 控制台（`http://192.168.48.140:9090`），点击 **Alerts** 标签，查看规则是否加载成功，以及是否有告警触发。

### 步骤 2：部署并配置 Alertmanager（可选，但若需邮件 / 钉钉等通知则必须）

Prometheus 触发告警后，需由 **Alertmanager** 进行**去重、分组、抑制**，并发送通知（如邮件、钉钉、Slack 等）。

#### 1. 下载并安装 Alertmanager

```bash
wget https://github.com/prometheus/alertmanager/releases/download/v0.25.0/alertmanager-0.25.0.linux-amd64.tar.gz
tar -zxvf alertmanager-0.25.0.linux-amd64.tar.gz
mv alertmanager-0.25.0.linux-amd64 /usr/local/alertmanager
```

#### 2. 配置 Alertmanager 通知方式

编辑 `alertmanager.yml`（位于 Alertmanager 目录），以**邮件通知**为例：

```yaml
global:
  smtp_smarthost: 'smtp.xxx.com:587'  # 邮件服务器地址（如网易、腾讯邮箱）
  smtp_from: 'your_email@xxx.com'     # 发件人邮箱
  smtp_auth_username: 'your_email@xxx.com'  # 邮箱账号
  smtp_auth_password: 'your_auth_code'      # 邮箱授权码（非登录密码）
  smtp_require_tls: false  # 若邮件服务器不支持 TLS，设为 false

route:
  receiver: 'email-receiver'
  group_by: ['alertname', 'instance']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 3h

receivers:
- name: 'email-receiver'
  email_configs:
  - to: 'target_email@xxx.com'  # 收件人邮箱
    send_resolved: true  # 告警恢复时也发送通知
```

#### 3. 启动 Alertmanager 并配置系统服务

```bash
cat > /etc/systemd/system/alertmanager.service << EOF
[Unit]
Description=Alertmanager
After=network.target

[Service]
User=root
ExecStart=/usr/local/alertmanager/alertmanager --config.file=/usr/local/alertmanager/alertmanager.yml
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
```

启动并设置开机自启：

```bash
systemctl daemon-reload
systemctl start alertmanager
systemctl enable alertmanager
```

#### 4. 配置 Prometheus 连接 Alertmanager

编辑 Prometheus 主配置文件 `prometheus.yml`，添加 Alertmanager 地址：

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: ['localhost:9093']  # Alertmanager 默认端口为 9093
```

重启 Prometheus：

```bash
systemctl restart prometheus
```

### 步骤 3：验证告警通知

手动触发一个告警（如让 `192.168.48.141` 内存使用率超过 80%），等待 1 分钟后，检查：

- Prometheus 的 **Alerts** 页面是否显示告警状态为 `Firing`。
- Alertmanager 的 Web 界面（`http://192.168.48.140:9093`）是否接收到告警。
- 收件邮箱是否收到告警邮件。

### 扩展：Grafana 告警（可选）

Grafana 也支持直接配置告警（需先配置数据源和通知渠道）：

1. 点击 Grafana 左侧菜单 **Alerting → Contact points**，添加通知渠道（如邮件、钉钉）。
2. 进入仪表盘的图表编辑页，在 **Alert** 标签页中配置告警条件，关联通知渠道即可。

通过以上步骤，你就可以在 Prometheus + Grafana 中实现完整的告警流程了。可根据需求调整告警规则、通知方式或添加更多告警场景（如磁盘空间不足、CPU 使用率过高等）。
