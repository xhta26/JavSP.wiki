## 快速开始

### 1. 准备配置文件

复制示例配置文件并根据需要修改：

```bash
cp config.docker.yml config.yml
```

**重要配置项说明：**

在 `config.yml` 中设置你的扫描目录：

```yaml
scanner:
  # 根据你的挂载目录设置，例如：
  input_directory: /data/unsorted     # 如果挂载到 /data/unsorted
  # 或
  input_directory: /volume/videos     # 如果挂载到 /volume/videos
  # 或
  input_directory: /media             # 默认 /media
  manual: false                       # Docker环境必须设置为 false
  
other:
  interactive: false                  # Docker环境必须设置为 false
  auto_exit: true                     # Docker环境必须设置为 true
```

**重要**：确保容器内的目录路径与配置文件中的 `scanner.input_directory` 一致！

### 2. 构建镜像

```bash
# 构建镜像
docker build -t javsp:latest .

# 或使用自定义标签
docker build -t my-javsp:v1.0 .
```

### 3. 运行容器

#### 基础运行（默认每天晚上12点执行）

```bash
docker run -d \
    --name javsp \
    --restart=always \
    -v /path/to/your/config.yml:/app/config.yml \
    -v /path/to/your/videos:/media \
    javsp:latest
```

#### 自定义定时任务时间

```bash
docker run -d \
    --name javsp \
    --restart=always \
    -e CRON_TIME="0 2 * * *" \
    -v /path/to/your/config.yml:/app/config.yml \
    -v /path/to/your/videos:/media \
    javsp:latest
```

#### 完整示例（带所有选项）

```bash
docker run -d \
    --name javsp \
    --restart=always \
    -e CRON_TIME="0 2 * * *" \
    -e RUN_ONCE=false \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /data/videos:/media \
    -v javsp-logs:/var/log \
    javsp:latest
```

### 4. 立即执行一次测试

如果想在启动后立即执行一次任务进行测试：

```bash
docker run -d \
    --name javsp \
    --restart=always \
    -e CRON_TIME="0 2 * * *" \
    -e RUN_ONCE=true \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /data/videos:/media \
    javsp:latest
```

## 动态目录配置示例

### 示例 1：单个媒体目录
```yaml
# config.yml
scanner:
  input_directory: /media

# Docker 运行命令
docker run -d \
    --name javsp \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /data/videos:/media \
    javsp:latest
```

### 示例 2：自定义目录路径
```yaml
# config.yml
scanner:
  input_directory: /volume/unsorted

# Docker 运行命令
docker run -d \
    --name javsp \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /nas/unsorted:/volume/unsorted \
    javsp:latest
```

### 示例 3：多级目录结构
```yaml
# config.yml
scanner:
  input_directory: /data/av/incoming

# Docker 运行命令
docker run -d \
    --name javsp \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /storage/av/incoming:/data/av/incoming \
    javsp:latest
```

## 环境变量

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `CRON_TIME` | `0 0 * * *` | Cron 表达式，定义任务执行时间 |
| `RUN_ONCE` | `false` | 启动时是否立即执行一次任务 |

### Cron 时间格式说明

Cron 表达式格式：`分 时 日 月 星期`

常用示例：
- `0 0 * * *` - 每天晚上12点
- `0 2 * * *` - 每天凌晨2点
- `0 */6 * * *` - 每6小时执行一次
- `0 0 */3 * *` - 每3天执行一次
- `0 2 * * 1` - 每周一凌晨2点

## 验证配置

容器启动后，检查日志确认配置正确：

```bash
# 查看启动日志
docker logs javsp

# 应该看到类似输出：
# JavSP Docker 定时任务启动器
# ================================
# 使用挂载的配置文件: /app/config.yml
# 正在读取配置文件中的扫描目录...
# 扫描目录: /data/av/incoming
# 扫描目录检查通过: /data/av/incoming
# 定时任务已设置:
#   执行时间: 0 2 * * *
#   扫描目录: /data/av/incoming
#   日志文件: /var/log/javsp.log
# Cron 服务已启动
# ================================
# 容器启动 - 立即执行一次刮削任务...
# 扫描目录: /data/av/incoming
# 开始时间: Mon Jun 23 08:29:00 UTC 2025
# [JavSP运行日志...]
# 任务执行完成 - 结束时间: Mon Jun 23 08:35:00 UTC 2025
# ================================
# 容器启动完成，后续将按定时计划执行...
```

## 目录结构

```
/app/
├── javsp/                  # 应用源码
├── config.yml             # 用户配置文件（挂载点）
└── ...

/your/custom/path/          # 视频文件目录（挂载点，根据配置文件设置）
/var/log/javsp.log         # 应用日志文件
```

## 日志查看

### 查看容器日志

```bash
# 查看实时日志
docker logs -f javsp

# 查看最近100行日志
docker logs --tail 100 javsp
```

### 查看应用日志

```bash
# 进入容器查看详细日志
docker exec -it javsp tail -f /var/log/javsp.log

# 或直接查看日志文件（如果挂载了日志卷）
tail -f /path/to/logs/javsp.log
```

## 管理命令

### 停止和启动

```bash
# 停止容器
docker stop javsp

# 启动容器
docker start javsp

# 重启容器
docker restart javsp
```

### 手动执行刮削

```bash
# 进入容器手动执行（路径会根据配置文件自动确定）
docker exec -it javsp /app/.venv/bin/python -m javsp -i "$(docker exec javsp python3 -c "
import yaml
with open('/app/config.yml', 'r', encoding='utf-8') as f:
    config = yaml.safe_load(f)
print(config['scanner']['input_directory'])
")"

# 或者简单使用（如果你知道配置的路径）
docker exec -it javsp /app/.venv/bin/python -m javsp -i /media
```

### 更新镜像

```bash
# 停止并删除旧容器
docker stop javsp
docker rm javsp

# 重新构建镜像
docker build -t javsp:latest .

# 重新运行容器
docker run -d \
    --name javsp \
    --restart=always \
    -e CRON_TIME="0 2 * * *" \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /data/videos:/your/custom/path \
    javsp:latest
```

## Docker Compose

创建 `docker-compose.yml` 文件：

```yaml
version: '3.8'

services:
  javsp:
    build: .
    container_name: javsp
    restart: always
    environment:
      - CRON_TIME=0 2 * * *
      - RUN_ONCE=false
    volumes:
      - ./config.yml:/app/config.yml
      - /data/videos:/media  # 确保与配置文件中的路径匹配
      - javsp-logs:/var/log
    networks:
      - javsp-network

volumes:
  javsp-logs:

networks:
  javsp-network:
    driver: bridge
```

使用 Docker Compose：

```bash
# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down
```

## 故障排除

### 1. 配置文件问题

确保配置文件格式正确，参考 `config.docker.yml` 示例：

```bash
# 验证配置文件语法
docker run --rm -v $(pwd)/config.yml:/app/config.yml javsp:latest python3 -c "
import yaml
with open('/app/config.yml', 'r', encoding='utf-8') as f:
    yaml.safe_load(f)
print('配置文件格式正确')
"
```

### 2. 动态目录配置错误

#### 配置文件读取失败
```bash
# 错误信息：ERROR: scanner.input_directory not found in config
# 解决：确保配置文件中有 scanner.input_directory 字段
```

#### 目录不存在警告
```bash
# 警告信息：警告: 扫描目录 /your/path 不存在
# 解决：检查 Docker 挂载路径是否与配置文件中的路径匹配
```

#### Python YAML 解析错误
```bash
# 错误信息：ERROR: Failed to parse config file
# 解决：检查配置文件 YAML 格式是否正确
```

### 3. 权限问题

确保挂载的目录具有正确的权限：

```bash
# 设置媒体目录权限
sudo chmod -R 755 /path/to/your/videos
sudo chown -R 1000:1000 /path/to/your/videos
```

### 4. 网络问题

如果需要使用代理，在配置文件中设置：

```yaml
network:
  proxy_server: 'http://proxy.example.com:8080'
```

### 5. 查看详细错误

```bash
# 查看完整的错误日志
docker exec -it javsp cat /var/log/javsp.log

# 检查 cron 任务状态
docker exec -it javsp cat /etc/cron.d/javsp

# 检查实际使用的扫描目录
docker exec -it javsp python3 -c "
import yaml
with open('/app/config.yml', 'r', encoding='utf-8') as f:
    config = yaml.safe_load(f)
print('配置的扫描目录:', config['scanner']['input_directory'])
"
```

## 性能优化

### 1. 调整爬取间隔

在配置文件中调整以下参数：

```yaml
crawler:
  sleep_after_scraping: PT2S  # 每部影片处理后等待时间

summarizer:
  extra_fanarts:
    scrap_interval: PT2S      # 下载剧照间隔时间
```

### 2. 网络超时设置

```yaml
network:
  timeout: PT15S              # 网络请求超时时间
  retry: 5                    # 重试次数
```

### 3. 资源限制

在运行容器时限制资源使用：

```bash
docker run -d \
    --name javsp \
    --restart=always \
    --memory=1g \
    --cpus=1 \
    -e CRON_TIME="0 2 * * *" \
    -v $(pwd)/config.yml:/app/config.yml \
    -v /data/videos:/media \
    javsp:latest
```

## 许可证

本项目基于 GPL-3.0 许可证，详见原项目 [Yuukiy/JavSP](https://github.com/Yuukiy/JavSP)。
