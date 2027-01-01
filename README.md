# blog.tani.cc

Vue 3 と Vite SSG で生成する静的ブログです。

## 開発

Node.js 24（`.node-version`）と Bun 1.3.14（`package.json`）を使用します。
依存関係は Bun で管理し、OG 画像の生成には Node.js を使います。

```sh
bun install --frozen-lockfile
bun run dev
```

記事は `src/pages/` 直下に Markdown で追加します。
既存記事のファイル名は公開 URL に使われるため、変更に注意してください。
OG 画像には frontmatter の `title` と `date` が入ります。

## 公開前の確認

```sh
bun run check
bun run build
bun run preview
```

- `check` は lint・整形確認、Vitest、型チェックを順に実行します。
- `bun run test:watch` でテストを継続実行できます。
- `build` は `public/og/` に画像を生成し、静的サイトを `dist/` に出力します。
- 開発中に画像だけ更新する場合は `bun run build:og` を実行します。

GitHub Actions は PR と main への push で検査とビルドを行い、
記事 HTML と OG 画像の出力を確認します。デプロイは行いません。
