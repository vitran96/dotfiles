# Dotfiles (chezmoi source)

Cross-platform dotfiles (Linux + Windows) managed by chezmoi. This folder is the chezmoi **source state**, not `$HOME`.

- Edit files here, never the applied copies in `$HOME`. Preview with `chezmoi apply --dry-run --verbose`, apply with `chezmoi apply`.
- Names follow chezmoi conventions: `dot_x` → `.x`, `*.tmpl` = Go template, `.chezmoitemplates/` = shared templates.
- OS differences go through templates (`.chezmoi.os`) and `.chezmoiignore`; keep both Linux and Windows working.
- Any new repo-only file at the root (docs, AI config) must be listed in `.chezmoiignore` so it is not deployed to `$HOME`.
- Never commit secrets; machine values live in `~/.config/chezmoi/chezmoi.toml` (see `chezmoid.dev.toml`).
- Version control: `jj`.

## AI config

Claude format is the source of truth (this file, `.claude/`). Other agents only point here (`AGENTS.md`, `GEMINI.md`); do not copy rules into them. Run the `ai-agnostic-sync` skill after editing.
