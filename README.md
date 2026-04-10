# TMS 子项目

基于 `eos-base`（`eos-core-sdk`）基座包构建的子项目示例。

## 开发启动

```bash
# 安装依赖
pnpm install

# 启动开发服务器（端口 8079）
pnpm dev

# 构建生产包
pnpm build:prod
```

## 项目结构

```
tms-app/
├── src/
│   ├── main.js          # 入口：调用 createEosApp() 接入基座
│   ├── App.vue          # 根组件（仅 <router-view />）
│   ├── router/
│   │   └── index.js     # 子项目路由配置（注入到基座菜单）
│   └── views/           # 子项目页面（按需添加）
├── .env.development     # 开发环境变量
├── .env.production      # 生产环境变量
├── vite.config.js       # Vite 配置（含 eos-base 别名指向）
├── uno.config.js        # UnoCSS 配置
└── package.json
```

## 如何添加页面

1. 在 `src/views/` 下新建页面组件
2. 在 `src/router/index.js` 的 `tmsRoutes` 中注册路由
3. 路由会自动注入到基座左侧菜单

## 使用基座提供的能力

```js
// 在组件中直接使用基座 store、工具等
import { useUserStore, useDict, request } from 'eos-base';

const userStore = useUserStore();
const { dictType } = useDict('sys_dict_type');
```

## 本地开发 vs 发布模式

- **本地开发**：`vite.config.js` 中通过别名 `eos-base → ../eos-core-sdk/src/index.js` 直接指向源码，无需构建基座
- **发布后**：将 `eos-core-sdk` 发布到私有 npm 仓库，子项目通过 `pnpm add eos-base` 安装，删除 `vite.config.js` 中的 alias 行即可
