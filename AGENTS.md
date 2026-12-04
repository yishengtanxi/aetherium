<!-- RDFZ lesson integration -->
# 万象记接入说明

平台配方使用 `build:rdfz`。Vite 从 `NEXT_PUBLIC_BASE_PATH` 设置课件挂载基址，生成 `dist/index.html`、资源和题库数据。服务产物为 `server-dist/rdfz.js`；构建脚本将官方 SDK 放在同目录的 `rdfz-runtime/server.cjs`，发布后入口的相对导入仍可解析。普通 `build` 和原独立服务入口保留。

平台服务通过 `startLessonApplication` 接收 `/api/health`、`/api/session` 和 `/api/chat`。健康检查先于身份或数据访问处理。前端 API 地址保留教师页面的 `/_teacher/<班级ID>/` 或 `/_teacher/_shared/` 前缀。图片诊断的 data URL 在服务端转换为平台图像消息；引导学习、追问、总结和真题筛选复用 `/api/chat`，模型调用在当前请求返回前完成。模型由平台选择，平台模式无需供应商地址、模型名或 Key。

当前课件没有按身份读写的业务接口。历史记录仍保存在本机 IndexedDB，不会同步到班级数据目录。页面加载、记录进度和收到身份快照都不会打开登录框。未来新增需要身份的用户操作时，可从 `src/lib/identity.ts` 导入 `requestLessonLogin`，只在用户主动操作时调用；入口也暴露 `window.rdfzLessonIdentity.requestLessonLogin()`。用 `currentLessonStudent()` 读取已确认会话，或 `await refreshLessonStudent()` 重新向 `/api/session` 确认。未来的按身份提交必须在服务端以当前请求的 `context.student` 或 `context.teacher` 校验权限，并在身份确认后使用 `context.dataScope.dataRoot`。

此候选基于源码和构建脚本核对，未在只读工作区执行构建或启动。
