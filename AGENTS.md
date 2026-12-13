# Beacon Docs — Agent Instructions

Single source of truth for Claude Code, Codex and any other agent (`CLAUDE.md` imports this file).

## Start here

1. Read `~/projects/estate/ESTATE.md` (private repo `synertek-cloud-services/estate`; `git pull` first) for where this site deploys and which Cloudflare account owns it. Do not copy estate facts into this file.
2. Read the newest entry in `PROJECT_LOG.md`. Append a dated entry when you finish meaningful work.
3. Read `STYLE.md` before touching design or CSS.
4. This repo is PUBLIC. No secrets, tokens or private estate details in commits.

## Project overview

Static knowledge base site for the Beacon open-source RMM platform.
Live at: **https://docs.runbeacon.net**
Repo: `https://github.com/synertek-cloud-services/beacon-docs`

## Rules

- Do NOT add `Co-Authored-By` or any AI-attribution lines to commits or PR bodies; commits carry Jeremy identity only
- Work on a branch and open a PR; do not push to `main`
- Docs content must describe current product behavior only (no previous-version or fallback wording); match the `beacon` repo and runbeacon.net
- Never commit `.envrc` — it contains live Cloudflare credentials
- Do not embed tokens in git remote URLs (`https://user:TOKEN@...`) — blocked by safety classifier. Use `gh auth git-credential` instead

## Stack

| Concern | Choice |
|---|---|
| Framework | Astro 5, `output: 'static'` |
| Hosting | Cloudflare Pages (no adapter, pure static) |
| Search | Pagefind (post-build: `astro build && pagefind --site dist`) |
| CSS | Hand-written scoped styles — no Tailwind, no utility framework |
| Content | Astro Content Collections (`src/content/kb/**/*.md`) |
| Package manager | pnpm |
| Deploy | GitHub Actions → `cloudflare/wrangler-action@v3` |

## Project structure

```
src/
  content/
    config.ts               # Zod schema for 'kb' collection
    kb/
      getting-started/
      installation/
      administration/
      using-beacon/
      remote-access/
      alerting-policies/
      integrations/
      troubleshooting/
      resources/
  data/
    categories.ts           # CATEGORIES array — source of truth for nav order/labels/icons
  layouts/
    BaseLayout.astro        # <html>, <head>, imports global.css
    KBLayout.astro          # Sidebar + main column
    ArticleLayout.astro     # Article + TOC, wraps KBLayout
  components/
    Sidebar.astro           # Collapsible <details> category tree
    CategoryCard.astro      # Landing page cards
    SearchBar.astro         # Pagefind UI wrapper
    TOC.astro               # In-article anchor nav
    EditLink.astro          # "Edit on GitHub" footer link
  pages/
    index.astro             # Landing: hero + 9 category cards
    404.astro               # 404 page (required for CF Pages fallback)
    kb/[...slug].astro      # Dynamic route for all articles
  styles/
    theme.css               # ALL CSS custom properties — edit only this to repaint
    global.css              # Reset, typography, prose, code blocks
```

## Content collection schema

```typescript
// src/content/config.ts
z.object({
  title: z.string(),
  category: z.string(),         // must match a slug in CATEGORIES
  subcategory: z.string().optional(),
  order: z.number(),            // controls position within category (lower = higher)
  updated: z.coerce.date(),
  tags: z.array(z.string()).optional(),
})
```

## Critical Astro 5 patterns

**Slug generation — strip the file extension.**
Astro 5 content collection `entry.id` includes the `.md` extension (e.g. `installation/agent-installation.md`). Always strip it before building URLs:

```ts
article.id.replace(/\.mdx?$/, '')
// "installation/agent-installation.md" → "installation/agent-installation"
// URL: /kb/installation/agent-installation/
```

This must be applied in:
- `src/pages/kb/[...slug].astro` — `params: { slug: article.id.replace(/\.mdx?$/, '') }`
- `src/components/Sidebar.astro` — `href={/kb/${article.id.replace(/\.mdx?$/, '')}/}`
- `src/pages/index.astro` — when building `firstHref` for category cards

**Pagefind — external from Rollup.**
`/pagefind/pagefind-ui.js` doesn't exist at build time (Pagefind runs after Astro). It's marked external in `astro.config.mjs` to prevent Rollup from trying to bundle it:

```js
vite: {
  build: { rollupOptions: { external: ['/pagefind/pagefind-ui.js'] } }
}
```

## Category card links

Category cards on `index.astro` must NOT link to `/kb/{category-slug}/` — those pages don't exist. They link to the **first article in the category** (sorted by `order`):

```ts
const catArticles = allArticles
  .filter(a => a.data.category === cat.slug)
  .sort((a, b) => a.data.order - b.data.order);
const firstHref = catArticles[0]?.id
  ? `/kb/${catArticles[0].id.replace(/\.mdx?$/, '')}/`
  : null;
```

## Deployment

**Cloudflare account:** Synertek (`jeremys@synertekcs.com`); account ID is in the gitignored `.envrc` and the deploy workflow. Run `wrangler whoami` before any manual deploy.
**CF Pages project name:** `beacon-docs`
**Custom domain:** `docs.runbeacon.net` (set in CF dashboard)

**Local deploy (with direnv):**
`.envrc` sets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` for the synertekcs.com account.
```bash
pnpm run build
wrangler pages deploy dist --project-name=beacon-docs
```

**CI/CD:** `.github/workflows/deploy.yml` runs on push and PR to `main` (`cloudflare/wrangler-action@v3`).
**Discrepancy to resolve:** ESTATE.md records beacon-docs as manual deploys only. After merging, verify on https://docs.runbeacon.net that the change is live; if not, deploy by hand with `--branch main`.
API token stored as GitHub secret `CLOUDFLARE_API_TOKEN`.

**`wrangler.toml` for Pages is minimal** — `account_id` is NOT supported for Pages projects:
```toml
name = "beacon-docs"
pages_build_output_dir = "dist"
```

## Known wrangler v4 gotchas

- `wrangler pages domain` subcommand was **removed** in v4 — manage custom domains in the CF dashboard
- `account_id` in `wrangler.toml` is rejected for Pages projects — use `accountId` in the workflow `with:` block instead

## Content status

33 articles across all 9 categories, all with full content — no stub placeholders remain. `remote-access` (7 articles) and `using-beacon`/`administration` were most recently expanded to cover Web Remote (consent, Elevate, multi-monitor/session targeting, file transfer/clipboard), Software Management, Reports, Network Discovery, Patch Management, and Entra ID SSO setup, none of which existed in the docs before 2026-08-26.
