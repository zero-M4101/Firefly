---
title: 从零搭一个能上线的博客
published: 2026-12-04
description: '关于B站番茄主理人零成本搭建Firefly（Astro）个人博客的补充'
image: ''
tags: [Astro, 部署, GitHub Pages, 踩坑]
category: 技术
draft: false
lang: ''
slug: deployment-notes
---
教学博客：https://blog.fqzlr.top/posts/tech/firefly-ai-blog-setup/  
补充: 关于第八步部署上线，新手目前推荐部署在Github上  
理由: vercel.app 因为被大量使用，自然而然被墙掉了，Cloudflare Workers的workers.dev也一样，你也可以让AI在网上搜集解决方案，如果你自己买域名的话这两个都没可以很好的帮助你部署  
操作如下：  
启用 GitHub Pages（在仓库设置里）  
打开：https://github.com/zero-M4101/Firefly/settings/pages  
设置项	Source	选 GitHub Actions（不要选 “Deploy from a branch”）  

检查 Actions 是否启用  
打开：https://github.com/zero-M4101/Firefly/settings/actions  
设置项	Actions permissions	  选 Allow all actions and reusable workflows  

如果这里是 “Disable actions” 或 “Allow select actions”，workflow 不会运行。  
之后会发生什么  

    你启用 Pages 后，因为刚才已经 push 过代码，可能不会自动触发
    需要再触发一次：去 https://github.com/xxxxx/Firefly/actions/workflows/deploy.yml
    点右侧 Run workflow → 选 master → Run workflow
部署成功后地址：https://xxxxx.github.io/Firefly/  
总结：这是一个小问题，不过需要你自己配合AI找到原因并决定解决方案。