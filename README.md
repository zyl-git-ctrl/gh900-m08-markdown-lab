## 常用資源與指令速查

更多官方語法說明請參考 [GitHub Markdown 官方文件](https://docs.github.com/en/get-started/writing-on-github)。

![GitHub Octocat 示意圖](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

### Markdown 常用對照表

| 語法類別 | 撰寫方式 | 常見用途 |
| :--- | :---: | :--- |
| 超連結 | `[文字](網址)` | 指向文件、API 規格或相關專案 |
| 圖片嵌入 | `![替代文字](圖片網址)` | 貼上錯誤截圖、架構圖（Alt text 支援螢幕閱讀器） |
| 行內程式碼 | `git status` | 在段落中標示檔名、指令或變數名稱 |

### 程式碼區塊語法高亮
```bash
git clone https://github.com/<your-username>/gh900-m08-markdown-lab.git
git status
```

```javascript
const greeting = (name) => `Hello, ${name}!`;
console.log(greeting("GitHub Markdown"));
```

## 發布前檢查清單 (Task Lists)

- [x] 完成專案介紹與基礎語法排版
- [x] 補齊指令範例與對照表格
- [ ] 完成 Pull Request 審查與合併

## 協作流程圖 (Mermaid)
```mermaid
flowchart LR
    A[建立功能分支] --> B[撰寫 Markdown 並預覽]
    B --> C[發起 Pull Request]
    C --> D{審查通過？}
    D -- 是 --> E[合併至 main]
    D -- 否 --> B
```
