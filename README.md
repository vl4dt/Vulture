# Vulture

**Cross-platform disk analysis and intelligent cleanup — Rust CLI + native GUI.**

> *"A vulture cleans what is dead, leaving only what lives."*

## Why I built this

Users accumulate digital clutter: orphaned files, unused apps, stale caches, registry bloat, temp files from uninstalled software. Existing tools are either **too aggressive** (risk data loss), **too dumb** (no intelligence about what a file actually is), or **too platform-locked**. I wanted one tool that is fast (Rust core), smart (rules + optional LLM analysis), and safe (quarantine with undo, registry backups, audit trail) — with both a scriptable CLI and a polished native GUI.

## What it does

- **Scan & classify** — parallel scanner classifies files into categories with scoring; app detection maps leftovers from uninstalled software.
- **Windows registry** — orphan detection with backup/restore.
- **LLM integration** — OpenAI, Anthropic, and local Ollama providers with encrypted API-key storage (AES-GCM), rate limiting, retry, streaming, and fallback; natural-language queries and explanations over scan results.
- **Safe cleanup** — quarantine + undo journal; nothing is deleted irreversibly by default.
- **Scheduled scans** — cron rules, startup runs, desktop notifications, and email reports.
- **Reports** — HTML / JSON / text output with trend tracking across scans (SQLite history via `sqlx`).
- **Security layer** — path guard, sandbox, and audit logging so the cleaner itself can't be turned into a liability.
- **Two surfaces** — `clap` CLI (with shell completions) + Tauri 2 GUI (tray icon, dialogs, notifications).

## Layout

```
crates/vulturius-core   scanner, analyzer, cleaner, llm, registry, scheduler, security, reporter
crates/vulturius-cli    command line (scan, analyze, clean, quarantine, undo, history, report)
crates/vulturius-gui    Tauri 2 desktop app
docs/                   ARCHITECTURE, USER_GUIDE, API, CONTRIBUTING
PLAN.md / PROGRESS.md   the phased build plan and its tracker
```

## Quick start

```bash
cargo build --release
# CLI
cargo run -p vulturius-cli -- scan --help
# GUI
cargo run -p vulturius-gui
```

## Status

**v0.1.0 — all 12 planned phases complete** (per `PROGRESS.md`): foundation, core engine, cleanup engine, registry, LLM integration, and the rest. Benchmarks and end-to-end tests included.

## License

MIT — see `LICENSE`.

---
*Built with agentic coding tools — the phased plan in `PLAN.md` was executed session by session with AI assistance, tracked in `PROGRESS.md`.*