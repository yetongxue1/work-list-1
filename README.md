# 工作清单

这是一个适合手机使用的静态工作清单网页，支持：

- 新增和编辑任务
- 修改备注、优先级、颜色
- 标记完成
- 导入和导出数据
- 添加到手机桌面
- 基础离线使用

## 本地文件

- `index.html`
- `manifest.webmanifest`
- `service-worker.js`
- `icon-192.svg`
- `icon-512.svg`
- `vercel.json`

## 发布到 Vercel

1. 把这个文件夹上传到一个 Git 仓库
2. 打开 Vercel 并导入这个仓库
3. Framework Preset 选择 `Other`
4. Build Command 留空
5. Output Directory 留空
6. 点击 `Deploy`

发布完成后，Vercel 会自动给你一个 `https://...vercel.app` 地址。

## 绑定自己的域名

如果你有自己的域名，可以在 Vercel 项目设置里添加域名，Vercel 会自动配置 HTTPS 证书。
