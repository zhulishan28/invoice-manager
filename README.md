# 发票管理网站（Invoice Manager）

一个可运行的前后端分离项目，覆盖以下需求：

- 一键导入发票（`png` / `jpg` / `jpeg` / `pdf`）
- 发票标签分类（多标签）
- 识别并记录展示 `个人自付`、`开票日期`
- 日历按天查看发票列表（例如 `2026-02-08`）
- 日历中对有发票的年、月、日做差异化样式标记

## 1. 技术栈

- 前端：React + Vite + react-day-picker + axios
- 后端：Node.js + Express + Multer + PostgreSQL (`pg`)
- 数据库：PostgreSQL（含建表 SQL 与初始化种子）

说明：OCR 当前使用 `mock 识别适配器`，接口已预留。你后续只需替换 `backend/src/services/ocrService.js` 为真实 OCR（如腾讯云/阿里云/百度 OCR）即可。

## 2. 项目结构

```text
invoice-manager
├── backend
│   ├── package.json
│   ├── .env.example
│   ├── sql
│   │   ├── schema.sql                # 数据库建表脚本
│   │   └── seed.sql                  # 初始化标签数据
│   ├── src
│   │   ├── index.js                  # 服务入口
│   │   ├── config.js                 # 环境配置
│   │   ├── db.js                     # PostgreSQL连接
│   │   ├── routes
│   │   │   ├── invoices.js           # 发票上传/查询/更新/打标签
│   │   │   ├── tags.js               # 标签CRUD
│   │   │   └── calendar.js           # 日历标记聚合查询
│   │   ├── services
│   │   │   └── ocrService.js         # OCR字段提取适配器（当前为mock）
│   │   └── utils
│   │       └── file.js               # 文件格式校验
│   └── uploads                        # 上传文件目录
├── frontend
│   ├── package.json
│   ├── .env.example
│   ├── index.html
│   ├── vite.config.js
│   └── src
│       ├── main.jsx
│       ├── App.jsx                   # 页面主逻辑
│       ├── api.js                    # API封装
│       ├── styles.css                # 页面样式（含年月日标记样式）
│       └── components
│           ├── UploadPanel.jsx       # 上传组件
│           ├── TagManager.jsx        # 标签管理
│           ├── CalendarPanel.jsx     # 日历组件
│           └── InvoiceList.jsx       # 当日发票列表 + 字段/标签编辑
└── scripts
    ├── start-backend.sh              # 后台启动后端
    ├── start-frontend.sh             # 后台启动前端
    └── stop-services.sh              # 停止前后端服务
```

## 3. 环境准备

1. Node.js >= 18
2. npm >= 9
3. PostgreSQL >= 14

## 4. 数据库操作（PostgreSQL）

### 4.1 创建数据库

```bash
createdb invoice_manager
```

### 4.2 初始化表结构和种子数据

```bash
cd backend
cp .env.example .env

# 根据你本地账号改 DATABASE_URL
# 例如: postgresql://postgres:postgres@localhost:5432/invoice_manager

npm install
npm run db:init
npm run db:seed
```

### 4.3 常用数据库命令

```bash
# 进入数据库
psql "postgresql://postgres:postgres@localhost:5432/invoice_manager"

# 查看表
\dt

# 查看发票数据
SELECT id, original_file_name, invoice_date, personal_pay_amount FROM invoices ORDER BY created_at DESC;

# 清空业务表（保留结构）
TRUNCATE TABLE invoice_tags, invoices, tags RESTART IDENTITY CASCADE;
```

## 5. 前后端服务启用/关闭

## 5.1 开发模式（推荐）

开两个终端：

终端 A（后端）：

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

终端 B（前端）：

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

访问地址：

- 前端：[http://localhost:5173](http://localhost:5173)
- 后端健康检查：[http://localhost:4000/api/health](http://localhost:4000/api/health)

停止方式：在各自终端按 `Ctrl + C`。

## 5.2 后台运行模式（脚本）

```bash
cd invoice-manager
./scripts/start-backend.sh
./scripts/start-frontend.sh
```

查看日志：

```bash
tail -f .backend.log
tail -f .frontend.log
```

关闭前后端：

```bash
./scripts/stop-services.sh
```

## 6. API 说明

统一前缀：`/api`

### 6.1 健康检查

- `GET /api/health`

### 6.2 发票接口

1. 上传发票（批量）
- `POST /api/invoices/import`
- `Content-Type: multipart/form-data`
- 参数：`files`（多文件）

```bash
curl -X POST "http://localhost:4000/api/invoices/import" \
  -F "files=@/absolute/path/invoice_2026-02-08_128.50.pdf" \
  -F "files=@/absolute/path/invoice_2026-02-08_56.00.jpg"
```

2. 按日期查询（列表）
- `GET /api/invoices/by-date?date=2026-02-08`

3. 列表查询（可按标签/日期）
- `GET /api/invoices?date=2026-02-08&tagId=1&page=1&pageSize=20`

4. 获取发票详情
- `GET /api/invoices/:id`

5. 修改 OCR 字段
- `PATCH /api/invoices/:id`
- Body:

```json
{
  "invoiceDate": "2026-02-08",
  "personalPayAmount": "128.50"
}
```

6. 绑定标签（覆盖更新）
- `POST /api/invoices/:id/tags`
- Body:

```json
{
  "tagIds": [1, 2]
}
```

7. 删除发票
- `DELETE /api/invoices/:id`

### 6.3 标签接口

1. 获取标签列表
- `GET /api/tags`

2. 新增标签
- `POST /api/tags`

```json
{
  "name": "交通",
  "color": "#10B981"
}
```

3. 修改标签
- `PATCH /api/tags/:id`

4. 删除标签
- `DELETE /api/tags/:id`

### 6.4 日历标记接口

1. 获取年/月/日标记数据
- `GET /api/calendar/markers`
- 返回示例：

```json
{
  "success": true,
  "data": {
    "years": [2026],
    "months": ["2026-02"],
    "days": {
      "2026-02-08": 3
    }
  }
}
```

前端规则：

- `years`：年份标记（弱强调）
- `months`：月份标记（中强调）
- `days`：日期标记（强强调，且保留数量）

## 7. OCR 字段说明

当前 `ocrService.js` 为 mock 版，规则如下：

1. 若文件名包含日期，自动识别为 `invoice_date`
   - 支持 `2026-02-08` 或 `2026_02_08`
2. 若文件名包含金额数字，最后一段数字作为 `personal_pay_amount`
3. 若识别不到，默认：
   - `invoice_date = 今天`
   - `personal_pay_amount = 0.00`

## 8. 可替换 OCR 实现建议

你可以在 `backend/src/services/ocrService.js` 中替换 `extractInvoiceFields` 方法：

1. 接入真实 OCR SDK
2. 提取 “开票日期”“个人自付”
3. 返回字段保持一致：
   - `invoiceDate`
   - `personalPayAmount`
   - `ocrConfidence`
   - `rawOcrText`

这样无需改动路由和前端。

## 9. 下一步建议

1. 增加登录鉴权（JWT）和用户隔离（`user_id`）
2. 增加审计日志写入（字段编辑历史）
3. 增加重复发票去重（文件 hash）
4. 引入异步队列做 OCR 任务（BullMQ / RabbitMQ）
