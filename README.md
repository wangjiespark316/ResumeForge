# ResumeForge · 在线简历生成器

![Vue](https://img.shields.io/badge/Vue-3.2-42b883)
![Vite](https://img.shields.io/badge/Vite-4-646cff)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-38bdf8)
![Pinia](https://img.shields.io/badge/Pinia-2-ffd859)

一个干净现代的在线简历生成器：用 Vue 3 + Tailwind CSS 构建，在浏览器里填好个人信息，一键导出成排版利落的 PDF 简历。

## ✨ 功能特性

- 📝 **在线编辑**：姓名、邮箱、电话等个人信息直接在页面上修改，所见即所得
- 📤 **一键导出 PDF**：基于 html2pdf.js，把简历预览原样导出为 PDF 文件
- 🎨 **现代样式**：Tailwind CSS 排版，简洁专业
- ⚡ **快**：Vite 构建，开发热更新、打包都很快
- 🗂️ **状态集中管理**：Pinia 管理简历数据，编辑和预览共用一份状态

## 🚀 快速开始

```bash
git clone https://github.com/wangjiespark316/ResumeForge.git
cd ResumeForge
npm install
npm run dev
```

其他命令（来自 `package.json`）：

| 命令 | 作用 |
|---|---|
| `npm run dev` | 启动 Vite 开发服务器 |
| `npm run build` | 构建生产版本 |
| `npm run preview` | 预览构建产物 |

## 📁 目录结构

```
ResumeForge/
├── index.html          # 入口页（标题：在线简历生成器）
├── public/             # 静态资源（favicon 等）
├── src/
│   ├── main.ts         # 应用入口
│   ├── App.vue         # 根组件
│   ├── index.css       # 全局样式（Tailwind）
│   ├── pages/          # 页面
│   ├── components/     # 组件
│   ├── store/          # Pinia 状态管理
│   └── assets/         # 资源文件
├── tailwind.config.js  # Tailwind 配置
├── vite.config.ts      # Vite 配置
└── package.json
```

## 🛠️ 技术栈

- [Vue 3](https://vuejs.org/) — 前端框架
- [Vite 4](https://vitejs.dev/) — 构建工具
- [Tailwind CSS 3](https://tailwindcss.com/) — 样式
- [Pinia 2](https://pinia.vuejs.org/) — 状态管理
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) — PDF 导出

## 📝 后记

在线演示暂未部署，clone 下来本地跑即可。仓库根目录没有单独的 LICENSE 文件，使用前请留意。
