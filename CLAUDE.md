# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

DevLog is a single-file personal developer journal app. Open `index.html` in a browser — no build, no dependencies, no server needed.

## Architecture

`index.html` contains three inline sections in order:

1. **`<style>` in `<head>`** — CSS Custom Properties define the design system. Two theme maps (`[data-theme="light"]` / `[data-theme="dark"]`) swap color variables. A blocking `<script>` before the stylesheet sets `data-theme` on `<html>` from localStorage or `prefers-color-scheme` to prevent FOUC.
2. **`<body>` HTML** — Semantic structure: sticky header (logo + theme toggle + new-post button), hero, search/tag-filter bar, log card list, empty state, footer, two modals (editor overlay + detail overlay), toast container.
3. **`<script>` at end of body** — Self-contained IIFE in strict mode. No framework; all DOM queries use a `$(sel)` shorthand that wraps `document.querySelector`.

## Data flow

- **Storage**: All posts in `localStorage` key `devlog_posts`. Theme preference in `devlog_theme`.
- **State model**: Each post is `{ id, title, tags: string[], content, date: ISO string }`.
- **Render pipeline**: `getFilteredPosts()` → filter by search query + active tag, sort by date desc → `renderLogs()` generates card HTML → `renderTagFilters()` rebuilds tag pills with counts.
- **Mutations**: `savePost()` creates or updates a post, persists to localStorage, triggers re-render, shows toast.
- **Demo data**: `DEMO_POSTS` array in JS is the seed data used on first visit (when localStorage is empty).

## Animation system

Three CSS easing tokens drive all motion:
- `--transition-fast` (180ms, `cubic-bezier(0.4,0,0.2,1)`) — hover/active states
- `--transition-smooth` (320ms, `cubic-bezier(0.65,0,0.35,1)`) — theme transitions, card enter
- `--transition-bounce` (400ms, `cubic-bezier(0.34,1.56,0.64,1)`) — modal slide-up, theme icon swap

Card entrance uses staggered CSS `animation-delay` (`.log-card:nth-child(n)`). Modal open/close uses class toggling on `.modal-overlay.open` with child transform transitions.

## Common pitfalls

- **Single quotes in demo content**: The `DEMO_POSTS` array uses single-quoted JS strings for `content`. Any literal single quote (e.g., `don't`) must be escaped as `don\'t` or the entire script block fails to parse.
- **New posts get an immediate `date: new Date().toISOString()`** — editing preserves the original date.
- **`escapeHtml()` runs on title/excerpt in card rendering** to prevent XSS, but detail view content is rendered through `renderMarkdownLike()` which produces raw HTML from trusted source (own localStorage data).
- **Tag parsing** splits on both `,` and `，` (full-width comma), trims whitespace, drops empty strings.

## OpenSpec workflow

This project uses [OpenSpec](https://github.com/Fission-AI/OpenSpec) for spec-driven development. All changes go through: explore → propose → apply → archive.

### Slash commands

| Command | Purpose |
|---------|---------|
| `/opsx:propose` | Create a change + generate all artifacts (proposal, specs, design, tasks) in one step |
| `/opsx:new` | Start a new change, step through artifacts one at a time |
| `/opsx:explore` | Think through a problem before committing to direction (no code changes) |
| `/opsx:apply` | Implement tasks from a change |
| `/opsx:continue` | Continue working on an existing change |
| `/opsx:ff` | Fast-forward: create all artifacts at once |
| `/opsx:verify` | Verify implementation matches artifacts |
| `/opsx:archive` | Archive a completed change |
| `/opsx:sync` | Sync specs after archive |
| `/opsx:bulk-archive` | Archive multiple changes at once |
| `/opsx:onboard` | Guided tutorial through a complete workflow cycle |

### Directory structure

```
openspec/                    ← OpenSpec root (created by `openspec init`)
├── specs/                   ← Current system specs (source of truth)
└── changes/                 ← Active and archived changes
    ├── <change-name>/       ← One folder per change
    │   ├── proposal.md      ← Why + what at a high level
    │   ├── design.md        ← Technical decisions and tradeoffs
    │   ├── specs/           ← Detailed requirements (WHEN/THEN/AND format)
    │   └── tasks.md         ← Implementation checklist
    └── archive/             ← Completed changes (decision history)
```

### Typical flow

1. `/opsx:propose "add search highlighting"` — generates all artifacts
2. Review proposal, specs, design, tasks — refine as needed
3. `/opsx:apply` — implements tasks one by one, checking boxes
4. `/opsx:archive` — moves change to archive, updates main specs

## Validation

```bash
node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8');for(const m of h.matchAll(/<script>([\s\S]*?)<\/script>/g)){fs.writeFileSync('_ck.js',m[1]);require('child_process').execSync('node --check _ck.js');fs.unlinkSync('_ck.js')}" && echo "OK"
```
