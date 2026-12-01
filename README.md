### Hi, I'm Ivan Yushenkov 👋

Android engineer. I build developer tooling around three things I care about:
**AI agents** that actually help (and don't leak your data), **build & CI infrastructure** for large Android monorepos, and **architecture** that stays simple as it grows.

Day to day: Kotlin, Android, Gradle. On the side: Swift, Go, Rust, Python, Claude Code plugins and MCP servers.

---

### ✨ Featured

#### [**Phasm**](https://github.com/yushman/phasm) · [Website](https://yushman.github.io/phasm/)

A ~28 MB, 100% native macOS AppKit & Swift IDE built around CLI AI agents — zero Electron, zero Chromium, zero WebView overhead.

- Embedded GPU-accelerated [Ghostty](https://ghostty.org/) terminal, code editors, and Git diffs in one unified tab space with flexible splits and multi-workspace support.
- Live agent hooks for **Claude Code**, **Codex**, and **Antigravity** (plus OpenCode and custom CLIs): track `Working` / `Needs Input` / `Done` / `Error` states, jump to the next agent needing attention (`⌘J`), and send file/line context (`⌘⇧L`).
- Built-in Git sidebar with unified & side-by-side diffs, hunk staging, inline diff review comments sent straight to an agent, and TextMate highlighting across 45 formats.
- Install: `brew install --cask yushman/tap/phasm`

#### [**SlimSpec**](https://github.com/yushman/slimspec) · [Website](https://yushman.github.io/slimspec/)

Lightweight spec-driven development in reverse — strong models don't need heavy specs, the work leaves compact specs behind on its way out.

- Runs the `explore → plan → apply → verify → ground` loop with mandatory red-green TDD and only two temporary files per change.
- Stores each module's spec in a compact nested `CLAUDE.md` (or `AGENTS.md`): where to look and what must not break, nothing else.
- Pure skills and agent definitions (no scripts, hooks, or CLI) for **Claude Code**, with installer support for **Codex**, **OpenCode**, **Antigravity**, **ZCode**, and **Qwen Code**.
- Install (Claude Code): `/plugin marketplace add yushman/slimspec` → `/plugin install slimspec@slimspec`

---

### Other projects

#### 🤖 AI & agents

- [**droidjudge**](https://github.com/yushman/droidjudge) — adversarial tests for AI agents inside Android apps: plant a prompt-injection payload into a notification, clipboard or intent, then assert on the tool calls the agent made. Plain instrumented tests, runs in your CI.
- [**review-shift**](https://github.com/yushman/review-shift) — reviews your local branches overnight and leaves a report and an apply-able patch by morning. `pipx install review-shift`
- [**logcat-mcp**](https://github.com/yushman/logcat-mcp) — MCP server in Go that gives AI assistants access to Android logcat via ADB.

#### ⚙️ Build & dev tooling

- [**lightning**](https://github.com/yushman/lightning) — flaky-test radar, build telemetry, remote build cache and affected-module test selection for Gradle & Android monorepos. Self-hosted, one Rust binary, no build plugins.
- [**looqlog**](https://github.com/yushman/looqlog) — single-binary log viewer with a local web UI for files and live stdin (`adb logcat` included). Logs never leave your machine. `cargo install looqlog`

#### 🧩 Kotlin & IDE

- [**EntityIt**](https://github.com/yushman/EntityIt) — KSP processor that generates entities and two-way mappers for domain classes. On Maven Central.
- [**literate**](https://github.com/yushman/literate) — IntelliJ plugin that fixes text typed in the wrong keyboard layout (`Ghbdtn` → `Привет`). On JetBrains Marketplace.

#### 🎮 Games

- [**orebound**](https://github.com/yushman/orebound) — single-player 2D space mining where gravity is the core skill: undock from the carrier, dive into a planet's gravity well for ore and climb back out before the fuel runs dry. Godot 4, prototype stage.
- [**pawnch**](https://github.com/yushman/pawnch) — Android chess for kids 6–12 where every capture is a full-screen character duel: impact, screen shake, VFX, sound and haptics instead of a piece silently vanishing. Godot 4, signed prototype.

---

### 📫 Contacts

[Telegram](https://t.me/yush_man) · [Habr Career](https://career.habr.com/chagiman)
