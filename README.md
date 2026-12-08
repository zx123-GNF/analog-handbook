# 大学课程复习系统

期末复习用的静态站点集合：章节学习、在线测试、模拟考试、错题本、速记专区、7 天复习计划。
全部为**单文件、零外部依赖**页面，不加载任何第三方脚本、字体或 CDN，弱网下一次即可打开。

## 在线地址

- 课程中心：https://zx123-gnf.github.io/analog-handbook/courses/
- 模拟电子技术（主站）：https://zx123-gnf.github.io/analog-handbook/
- Cloudflare Pages 镜像：https://analog-handbook.pages.dev/（国内访问不稳定，见下文）

## 目录结构

| 路径 | 课程 | 章节 | 题库 |
|---|---|---|---|
| `/` | 模拟电子技术 | 8 | 593 |
| `/circuit-analysis/` | 电路分析基础 | 7 | 451 |
| `/digital-circuits/` | 数字电路 | 7 | 430 |
| `/complex-analysis/` | 复变函数 | 7 | 413 |
| `/probability/` | 概率论 | 7 | 431 |
| `/calculus-1/` | 高等数学上 | 7 | 408 |
| `/calculus-2/` | 高等数学下 | 7 | 414 |

共 7 门课程、50 章、3140 道题。

每门课的顶部导航都有「课程中心」入口，可互相跳转。

## 内容来源

- 模电主站：`C:\Users\31860\Desktop\模电\deploy\index.html`
- 其余六门课：`E:\学习网站\<课程名>\<课程名>.html`

改动源文件后重新发布：

```bash
node tools/extract_meta.js tools/meta.json   # 提取各课元数据（新增课程时需要）
node tools/build_hub.js                      # 重新生成课程中心页
node tools/patch_nav.js                      # 给各站补「课程中心」导航入口
node tools/sync_repo.js                      # 同步进本仓库
git add -A && git commit -m "update" && git push
```

## 关于国内访问速度

GitHub Pages 在国内实测 0.7–1.3 秒可打开；Cloudflare Pages 免费版在国内会被路由到洛杉矶，
首字节 2–3 秒且大文件传输易中断，仅建议作为海外访问的镜像。
