# 网络故障排查助手

基于 React + Vite + TailwindCSS 的网工智能助手，支持笔记管理、故障手册、命令速查和 AI 问答功能。

## 功能特性

- 📝 **笔记管理** - 创建、编辑、分类管理网络技术笔记
- 🔧 **故障手册** - 常见网络故障案例与排查步骤
- 💻 **命令速查** - 多平台（Windows/Linux/Huawei/Cisco）命令参考
- 🤖 **AI 问答** - 接入 GPT 的智能问答助手

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## AI 功能配置

1. 复制 `.env.example` 为 `.env.local`
2. 填入您的 OpenAI API Key：

```env
VITE_AI_PROVIDER=openai
VITE_AI_API_KEY=your-api-key-here
VITE_AI_BASE_URL=https://api.openai.com/v1
VITE_AI_MODEL=gpt-3.5-turbo
```

### 国内用户

如果无法直接访问 OpenAI API，可以使用代理接口：

```env
VITE_AI_BASE_URL=https://your-proxy-url/v1
```

## 部署到 Vercel

### 方式一：GitHub 导入

1. 将项目推送到 GitHub
2. 在 [Vercel](https://vercel.com) 导入项目
3. 配置环境变量
4. 部署

### 方式二：Vercel CLI

```bash
npm i -g vercel
vercel
```

## 项目结构

```
├── src/
│   ├── api/           # AI API 调用
│   ├── components/    # React 组件
│   ├── data/          # 静态数据
│   ├── hooks/         # 自定义 Hooks
│   ├── pages/         # 页面组件
│   ├── App.jsx        # 主应用
│   ├── main.jsx       # 入口文件
│   └── index.css      # 全局样式
├── api/               # Vercel Serverless Functions
├── public/            # 静态资源
└── index.html         # HTML 入口
```

## 技术栈

- **框架**: React 18
- **构建**: Vite
- **样式**: TailwindCSS
- **AI**: OpenAI API (GPT-3.5-turbo)
- **部署**: Vercel