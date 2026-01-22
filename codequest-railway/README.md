# CodeQuest - Railway 快速部署

## 📁 项目结构（正确的）

```
codequest-railway/          ← 这是根目录，上传整个文件夹
├── backend/                ← 后端代码
│   ├── src/
│   ├── prisma/
│   └── package.json
├── package.json           ← 根配置
├── railway.json           ← Railway配置
├── nixpacks.toml         ← 构建配置
├── Procfile              ← 进程配置
└── start.sh              ← 启动脚本
```

## 🚀 部署步骤

### 方法一：GitHub 部署（推荐）

1. **上传到 GitHub**
   ```bash
   cd codequest-railway
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/你的用户名/codequest.git
   git push -u origin main
   ```

2. **在 Railway 部署**
   - 访问 https://railway.app/new
   - 选择 "Deploy from GitHub repo"
   - 选择你的仓库
   - Railway 会自动检测配置并开始部署

3. **添加数据库**
   - 点击 "+ New" → "Database" → "Add PostgreSQL"

4. **设置环境变量**
   - 点击你的服务 → "Variables"
   - 添加：
     ```
     ANTHROPIC_API_KEY=sk-ant-你的密钥
     JWT_SECRET=随机生成一个复杂字符串
     JWT_REFRESH_SECRET=另一个随机复杂字符串
     DATABASE_URL=${{Postgres.DATABASE_URL}}
     NODE_ENV=production
     ```

### 方法二：Railway CLI 部署

1. **安装 Railway CLI**
   ```bash
   npm install -g @railway/cli
   ```

2. **部署**
   ```bash
   cd codequest-railway
   railway login
   railway init
   railway up
   ```

3. **添加数据库**
   ```bash
   railway add
   # 选择 PostgreSQL
   ```

4. **设置环境变量**
   ```bash
   railway variables set ANTHROPIC_API_KEY=sk-ant-你的密钥
   railway variables set JWT_SECRET=你的密钥
   railway variables set NODE_ENV=production
   ```

### 方法三：手动上传（不推荐）

如果你已经手动上传了文件夹：

1. 确保上传的是 `codequest-railway` **文件夹里的内容**，不是文件夹本身
2. 正确的结构应该是：
   ```
   你的Railway项目/
   ├── backend/
   ├── package.json
   ├── railway.json
   └── ...
   ```
   
   **错误的结构**（你现在的情况）：
   ```
   你的Railway项目/
   └── codequest-deploy/    ← 多了一层
       ├── backend/
       └── ...
   ```

3. 解决方法：
   - 删除现在的部署
   - 重新上传时，进入 `codequest-railway` 文件夹内部
   - 上传**文件夹内的所有文件**，不是文件夹本身

## ✅ 部署检查清单

部署前确认：

- [ ] `package.json` 在根目录
- [ ] `railway.json` 在根目录  
- [ ] `start.sh` 在根目录
- [ ] `backend/` 文件夹存在
- [ ] 已添加 PostgreSQL 数据库
- [ ] 已设置所有必需的环境变量

## 🔍 验证部署

部署成功后：

1. **检查健康状态**
   ```bash
   curl https://你的应用.railway.app/health
   ```
   
   应该返回：
   ```json
   {"status":"ok","timestamp":"...","uptime":...}
   ```

2. **测试 API**
   ```bash
   curl https://你的应用.railway.app/api/v1/courses
   ```

## 🐛 常见问题

### 问题：还是提示找不到 start.sh

**原因**：文件结构不对，多了一层文件夹

**解决**：
```bash
# 在本地重新整理
cd codequest-railway
ls -la  # 应该直接看到 package.json, start.sh 等文件

# 如果看到的是 codequest-deploy/ 文件夹，说明结构错了
# 应该进入文件夹内部再上传
```

### 问题：构建失败

**检查**：
1. Node.js 版本（应该是 18+）
2. package.json 是否在根目录
3. backend/package.json 是否存在

### 问题：数据库连接失败

**解决**：
1. 确认已添加 PostgreSQL 服务
2. 确认环境变量 `DATABASE_URL` 设置为 `${{Postgres.DATABASE_URL}}`
3. 等待数据库完全启动（可能需要几分钟）

### 问题：API 返回 500 错误

**检查日志**：
```bash
railway logs
```

常见原因：
- 环境变量未设置
- 数据库迁移未运行
- API 密钥无效

## 📞 需要帮助？

如果还有问题，请提供：
1. 错误日志截图
2. 文件结构截图（`ls -la` 的输出）
3. Railway 控制台的错误信息
