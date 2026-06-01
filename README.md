# 🎮 童年时光机 · 六一限定穿越游戏

> 一款穿越回90年代深圳的互动游戏

## 🚀 快速开始

直接在浏览器中打开 `childhood-time-machine.html` 即可开始游戏！

## 📦 部署到 GitHub Pages

### 方法一：手动部署（推荐）

1. **在 GitHub 上创建新仓库**
   - 访问 [github.com/new](https://github.com/new)
   - 创建一个新的公共仓库（例如：`childhood-time-machine`）

2. **上传文件**
   - 进入仓库的 **Code** 页面
   - 点击 **Add file** → **Upload files**
   - 上传以下文件：
     - `childhood-time-machine.html`
     - `index.html`

3. **启用 GitHub Pages**
   - 进入仓库的 **Settings** → **Pages**
   - 在 **Source** 部分选择：
     - Branch: `main` 或 `master`
     - Folder: `/ (root)`
   - 点击 **Save**

4. **访问游戏**
   - 等待几分钟后，访问 `https://your-username.github.io/your-repo-name/`

### 方法二：使用 GitHub Actions（自动部署）

创建 `.github/workflows/deploy.yml` 文件：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

## 🎯 游戏功能

- ✅ 5个站点的童年回忆之旅
- ✅ 声音密码挑战（带音效）
- ✅ 背景音乐控制
- ✅ 页面导航（返回上一页）
- ✅ 复古 CRT 视觉效果
- ✅ 响应式设计

## 🛠️ 技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式和动画
- **JavaScript** - 交互逻辑
- **Web Audio API** - 音效生成

## 📁 项目结构

```
Project-yujun/
├── childhood-time-machine.html  # 主游戏文件
├── index.html                   # 重定向文件
├── deploy.sh                    # 部署脚本（Linux/Mac）
└── README.md                    # 项目说明
```

## 📱 兼容性

- ✅ Chrome（推荐）
- ✅ Firefox
- ✅ Safari
- ✅ Edge

## 📝 License

MIT License - 自由使用和分享！

---

🎉 祝你游戏愉快！六一儿童节快乐！
