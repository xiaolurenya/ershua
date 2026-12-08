# 二刷 · 错题回炉工作台

本地错题本：记录错题 → 自动排回炉 → 抽题测练 → 专注计时，配套小学到初中按人教版 / 浙教版 / 苏教版分好的学习资料。

- 纯静态、离线可用、数据只存在浏览器
- 镜像：`xiaoluya/ershua:latest`
- 介绍页：https://xiaolurenya.github.io/ershua/

## 用 Docker 跑

```sh
docker pull xiaoluya/ershua:latest
docker run -d --name ershua -p 19882:80 --restart unless-stopped xiaoluya/ershua:latest
```

打开 `http://设备IP:19882`。

## 授权

免费试用 5 天，永久授权 19.9 元，激活码联系作者（QQ 435675554）。

## 作者

小路人 · QQ 435675554
