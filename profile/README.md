<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thetessera/tessera/main/assets/tessera-wordmark-dark.svg">
  <img src="https://raw.githubusercontent.com/thetessera/tessera/main/assets/tessera-wordmark.svg" alt="Tessera" width="200">
</picture>

A page builder for Vue where pages are edited by your users and by AI, and every change passes the same checks.

A page is plain JSON. Before it is saved or drawn, it is checked against a schema of the blocks and props you allow: in the editor, on your server, and for pages that come from AI or an import. The checks are written once and run the same in the browser, in Node and on any backend.

| Repository | What is in it |
|---|---|
| [**tessera**](https://github.com/thetessera/tessera) | The checks, the Vue editor and renderer, and the `tessera` command for servers |
| [**laravel**](https://github.com/thetessera/laravel) | A Laravel validation rule. A read-only copy for Packagist: changes go to `tessera` |

```sh
npm install @thetessera/vue @thetessera/core
```

Early stage: the API may change before 1.0. MIT licensed.
