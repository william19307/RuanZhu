# CLAUDE.md — 软著助手开发指南

## 项目概述

这是一个帮助用户完成软件著作权登记材料的工具，核心价值是**把繁琐的格式要求自动化**，让用户只需填写业务信息，工具负责所有排版和打包。

## 开发分支

主要开发在 `claude/gui-copyright-tool-design-Pd7yE` 分支上进行。

## 技术栈

- Next.js 15 (App Router)
- TypeScript（严格模式，禁止 `any`）
- shadcn/ui + Tailwind CSS
- docx（生成 Word 文档）
- pdf-lib（生成 PDF）
- zustand（客户端状态管理）
- localStorage 持久化项目数据

## 代码规范

- 组件用函数式写法，不用 class
- 文件命名：组件 PascalCase，工具函数 camelCase，页面目录 kebab-case
- 类型定义集中在 `src/types/`，不要在组件内 inline 复杂类型
- 不写多余注释，代码自解释为主
- 不引入没用到的依赖

## 关键业务逻辑

### 代码提取规则

版权局要求：源代码共 60 页，前 30 页 + 后 30 页。

```
每页约 50 行 → 前 1500 行 + 后 1500 行
如果总行数 <= 3000，则取全部
```

文件扫描顺序：按文件路径字母序排列，优先处理核心业务文件。

默认排除目录：`node_modules`, `.git`, `dist`, `build`, `.next`, `__pycache__`, `target`, `vendor`

### 文档格式规范（硬编码，不允许用户修改）

```
字体：Courier New 10.5pt（代码）/ 宋体 10.5pt（中文说明）
行距：固定值 16pt
页边距：上下 2.54cm，左右 3.17cm
页眉：软件名称（居中）
页脚：第 X 页（居右）
```

### 项目数据结构

```typescript
interface Project {
  id: string
  createdAt: string
  updatedAt: string
  step: 1 | 2 | 3 | 4 | 5  // 当前进度

  softwareInfo: {
    name: string             // 软件名称
    version: string          // 版本号，如 V1.0
    completionDate: string   // 开发完成日期
    publishDate?: string     // 首次发表日期
    description: string      // 软件简介
    languages: string[]      // 开发语言
    platforms: string[]      // 运行平台
  }

  applicantInfo: {
    type: 'individual' | 'company'
    name: string
    idNumber: string         // 身份证号 or 统一信用代码
    contact: string
    phone: string
    email?: string
    address: string
  }

  codeConfig: {
    sourceDir?: string       // 本地目录路径（桌面版）
    excludeDirs: string[]
    includeExtensions: string[]
    totalLines?: number
    outputFormat: 'docx' | 'pdf'
  }

  generatedFiles: {
    applicationForm?: string  // 生成文件的路径/blob URL
    sourceCode?: string
    userManual?: string
    description?: string
  }
}
```

## 页面路由结构

```
/                          → 项目列表
/project/new               → 新建项目（跳转到 step 1）
/project/[id]              → 自动跳转到当前步骤
/project/[id]/step/1       → 软件信息
/project/[id]/step/2       → 申请人信息
/project/[id]/step/3       → 代码处理
/project/[id]/step/4       → 文档生成
/project/[id]/step/5       → 打包导出
```

## AI 集成（可选）

用户手册生成可调用 Claude API：

```typescript
// 调用时传入软件信息，让 Claude 生成用户手册草稿
// 模型：claude-sonnet-4-6
// 用户可编辑后再导出
// API Key 由用户自行配置，存储在 localStorage（不传服务端）
```

## 常见坑

1. **文件系统访问**：Web 版本用 `<input type="file" webkitdirectory>` 读取目录，Tauri 版本用 `@tauri-apps/api/fs`
2. **大文件处理**：代码扫描要用 Web Worker，避免阻塞 UI
3. **docx 生成**：用 `docx` 库（npm），不是 `docxtemplater`，前者 API 更好用
4. **PDF 页码**：pdf-lib 需要在所有页面添加完后再统一写页码

## 不要做的事

- 不要把用户代码或个人信息发送到任何外部服务（除非用户主动配置 AI 功能）
- 不要让用户手动调整代码页的字体/行距（这是硬性规范，调错了版权局不受理）
- 不要过度设计，MVP 阶段只需要能跑通完整流程
