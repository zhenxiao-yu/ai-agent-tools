<h1 align="center">AI Agent Tools</h1>

<p align="center">
  A Windows-first, local-first toolkit for AI-assisted coding.<br>
  PowerShell automation around Ollama, a Streamlit control dashboard, and advisory multi-agent prompts.
</p>

<p align="center">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-blue">
  <img alt="Shell: PowerShell" src="https://img.shields.io/badge/shell-PowerShell-5391FE">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Status: Experimental" src="https://img.shields.io/badge/status-experimental-orange">
</p>

<p align="center">
  <a href="#what-this-is">What this is</a> •
  <a href="#status">Status</a> •
  <a href="#prerequisites">Prerequisites</a> •
  <a href="#getting-started">Getting started</a> •
  <a href="#whats-included">What's included</a> •
  <a href="#safety-model">Safety model</a> •
  <a href="#documentation">Documentation</a>
</p>

---

## What this is

AI Agent Tools is a personal toolkit for running AI coding assistance locally on
Windows. It is built so that when paid API credits (for example Codex or Claude)
run out, you can keep working with a local model through [Ollama](https://ollama.com/).

The toolkit has three parts:

- **PowerShell scripts** that install and check the local stack, start and stop
  services, run conservative one-task workers against a repo, and produce health
  and diagnostic reports.
- **A Streamlit dashboard** that gives a single control surface for service
  status, model routing, automation runs, scheduled tasks, provider keys, and
  reports.
- **Advisory multi-agent prompts** that run a sequence of role prompts (Product
  Manager, Tech Lead, Developer, QA, Reviewer, DevOps) against a repo to produce
  a written plan. These prompts are advisory only; they do not edit files.

The guiding idea is small, reviewable steps:

```text
inspect -> pick one small task -> branch -> edit -> validate -> report -> review -> stop
```

## Status

This is a personal, experimental toolkit. It is shaped around one developer's
Windows machine and workflow. Treat it as a reference and a starting point, not a
polished product:

- It targets Windows and PowerShell. There is no macOS or Linux path.
- Most scripts assume the toolkit lives at `C:\ai-agent-tools` (see
  [Getting started](#getting-started)).
- Behavior depends on your local tools (Ollama, VS Code, Git, Node, Python) and
  your hardware.

## Prerequisites

Required for the core local workflow:

- **Windows 10 or 11.**
- **PowerShell.** The scripts run under Windows PowerShell 5.1; some prefer
  PowerShell 7 (`pwsh`) when it is available.
- **[Ollama](https://ollama.com/)** with the primary model pulled:

  ```powershell
  ollama pull qwen2.5-coder:14b
  ```

- **Git** on `PATH`.

Used by specific tools (install only what you need):

- **Node.js and npm** — required by the web repo worker
  (`run-web-ai-worker.ps1`) and Playwright setup.
- **Python 3** — required to create the dashboard virtual environment.
- **[GitHub CLI](https://cli.github.com/) (`gh`)** — used by health and pipeline
  scripts to read CI and repository state.
- **[Aider](https://github.com/Aider-AI/aider)** — the editing engine the web
  repo worker drives.
- **VS Code** with the **[Cline](https://github.com/cline/cline)** extension —
  for interactive, in-editor agent work.
- **[uv](https://github.com/astral-sh/uv)** — required by the optional
  `free-claude-code` proxy.

The bootstrap scripts can install several of these for you via `winget`. See
[Getting started](#getting-started).

## Getting started

> **Path note.** Most scripts set `$Root = "C:\ai-agent-tools"` internally and
> read prompts, configs, logs, and reports from there. The simplest path is to
> clone the repository to that exact location. The dashboard scripts
> (`start-dashboard.ps1`, `open-dashboard.ps1`) resolve paths from the
> repository root, so the dashboard also works from other locations.

### 1. Clone the repository

```powershell
git clone https://github.com/zhenxiao-yu/ai-agent-tools.git C:\ai-agent-tools
cd C:\ai-agent-tools
```

### 2. Inspect, then install what is missing

The numbered scripts in `scripts/` run in order. The first one only reads system
state and changes nothing:

```powershell
# Read-only: report what is installed and what is missing
powershell -ExecutionPolicy Bypass -File scripts\00-inspect-system.ps1

# Install missing tools via winget, pip, and VS Code extensions
powershell -ExecutionPolicy Bypass -File scripts\01-install-missing.ps1

# Pull the local coding model and run a tiny generation test
powershell -ExecutionPolicy Bypass -File scripts\02-setup-models.ps1

# Validate the full setup
powershell -ExecutionPolicy Bypass -File scripts\03-validate-setup.ps1
```

### 3. Start the local model stack

This starts Ollama if it is not already running, confirms the model is present,
and runs a short model test:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start-local-model-stack.ps1
```

### 4. Open the dashboard

The first run creates a local Python virtual environment under `dashboard\.venv`
and installs Streamlit, so it may take a moment:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\open-dashboard.ps1
```

The dashboard runs at `http://127.0.0.1:8501`.

### 5. Run a health check

```powershell
powershell -ExecutionPolicy Bypass -File scripts\doctor-local-ai.ps1
```

This writes a Markdown report to `reports\doctor-<timestamp>.md` covering the
dashboard, Ollama API, the optional proxy, installed tools, VS Code extensions,
Ollama models, and scheduled tasks.

## What's included

### PowerShell scripts (`scripts/`)

Roughly 55 scripts. Run any of them with:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\<script-name>.ps1
```

Grouped by purpose:

| Area | Scripts (examples) | What they do |
|------|--------------------|--------------|
| Setup | `00-inspect-system`, `01-install-missing`, `02-setup-models`, `03-validate-setup` | Ordered bootstrap: inspect, install, pull models, validate |
| Local stack | `start-local-model-stack`, `stop-local-model-stack`, `ensure-ollama-autostart`, `tune-ollama` | Start/stop Ollama and tune its runtime |
| Dashboard | `start-dashboard`, `open-dashboard`, `refresh-dashboard-status`, `create-dashboard-shortcut` | Run and manage the Streamlit dashboard |
| Health & diagnostics | `doctor-local-ai`, `health-local-ai-stack`, `provider-health`, `make-diagnostic-bundle` | Probe services and write reports |
| Repo worker | `run-web-ai-worker`, `run-web-ai-worker-paid`, `run-agent-pipeline`, `run-ai-reviewer` | Conservative, branch-based AI passes over a repo |
| Repo checks | `repo-health-scan`, `repo-validation-runner`, `audit-web-repo`, `check-github-pipelines` | Scan and validate target repositories |
| Scheduling | `install-scheduled-web-worker`, `remove-scheduled-web-worker`, `morning-review` | Windows scheduled-task automation |
| Models & providers | `compare-models`, `test-local-model`, `test-provider-model`, `manage-provider-secrets` | Compare and test models; manage provider keys |
| free-claude-code proxy | `start-free-claude-code-proxy`, `stop-free-claude-code-proxy`, `test-free-claude-code-proxy` | Run the optional Anthropic-compatible local proxy |
| Terminal & editor | `setup-beautiful-terminal`, `rollback-terminal-setup`, `open-ai-tools-vscode` | Terminal theme and VS Code helpers |

Most scripts have a comment-based help header. View it with:

```powershell
Get-Help scripts\run-web-ai-worker.ps1 -Full
```

#### The conservative web repo worker

`run-web-ai-worker.ps1` is the most opinionated script and a good example of the
safety model. It runs one small AI task against a Node/web repo and is built to
be hard to misuse:

```powershell
# Always dry-run first against a real repo
powershell -ExecutionPolicy Bypass -File scripts\run-web-ai-worker.ps1 -RepoPath "C:\path\to\your\repo" -DryRun

# Real one-task run (still never commits or pushes)
powershell -ExecutionPolicy Bypass -File scripts\run-web-ai-worker.ps1 -RepoPath "C:\path\to\your\repo" -BaseBranch main
```

It refuses to run on a dirty repository, creates an isolated `ai/web-auto-*`
branch, runs Aider for a single task, runs detected validation scripts
(`lint`, `typecheck`, `build`, `test`, `e2e`), flags risky changed files (such as
`.env`, secrets, migrations, payment code), and never commits or pushes. If the
run produces no diff, the branch is discarded automatically. Each run writes a
log and a Markdown report.

#### The advisory multi-agent pipeline

`run-agent-pipeline.ps1` runs the six role prompts in `team/prompts/` in
sequence against a repo and writes a combined report to
`team/reports/pipeline-<timestamp>.md`. Each role calls the local Ollama model
with its prompt plus repository context (git status, diff, package scripts,
recent worker log, recent `gh` runs). The pipeline is advisory and never edits
files:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\run-agent-pipeline.ps1 -RepoPath "C:\path\to\your\repo"
```

### Streamlit dashboard (`dashboard/`)

A modular Streamlit app (`dashboard/app.py`) with eight pages:

| Page | Purpose |
|------|---------|
| Home | Service status and overview |
| Automation | Automation controls and routing |
| Runs | Worker run history |
| Reports | Generated reports |
| Scheduler | Scheduled-task management |
| Providers | Paid provider key configuration |
| Models | Model profiles and selection |
| Settings | Dashboard settings, including safety mode |

By design the dashboard keeps paid providers manual and keeps commits and pushes
explicit. Code is organized into `config`, `data`, `services`, `pages`, and `ui`
modules.

### Multi-agent prompts (`team/prompts/`)

Six role prompts used by the advisory pipeline:

- `01-product-manager.md` — pick one small task
- `02-tech-lead.md` — turn the task into an execution plan
- `03-developer.md` — describe the implementation path
- `04-qa.md` — recommend and run validation
- `05-reviewer.md` — review the current diff
- `06-devops.md` — review CI and DevOps signals

### Model profiles (`configs/model-profiles.json`)

A local-first default with optional paid workers. The default and fallback are
both local Ollama (`qwen2.5-coder:14b`). Paid profiles are defined for DeepSeek,
Qwen, Kimi, SiliconFlow, OpenRouter, and Z.ai (GLM), each gated behind its own
API key environment variable. Provider key templates live in
`configs/providers/`.

### free-claude-code proxy (optional)

`free-claude-code` is an embedded helper (a separate nested repository) that runs
a local Anthropic-compatible proxy. It lets Claude Code-style clients talk to a
local Ollama model. It is not Anthropic Claude and does not make local models as
capable as Claude; it only provides a compatible API surface. It requires `uv`
and a local `.env` with a proxy token. See
[FREE_CLAUDE_CODE_SETUP.md](configs/FREE_CLAUDE_CODE_SETUP.md).

### Terminal theme (`terminal/`)

An Oh My Posh theme (`cyber-2026.omp.json`) with a preview image. Install it with
`scripts\setup-beautiful-terminal.ps1` and revert with
`scripts\rollback-terminal-setup.ps1`.

![Terminal theme preview](terminal/prism-glass-2026.png)

## Safety model

The toolkit is built to avoid surprising or destructive automation:

- No automatic pushes to `main` or `master`.
- No force pushes.
- No automatic commits by default.
- Workers refuse to run on a dirty repository.
- Secrets, `.env` files, keys, and production config are treated as off-limits
  and flagged when changed.
- Paid providers stay manual; commits and pushes stay explicit in the dashboard.

These rules are also documented in [AGENTS.md](AGENTS.md) and
[SECURITY.md](SECURITY.md).

## Documentation

Setup and workflow guides live in `configs/`:

| Document | Topic |
|----------|-------|
| [DASHBOARD_SETUP.md](configs/DASHBOARD_SETUP.md) | Dashboard setup |
| [LOCAL_MODELS.md](configs/LOCAL_MODELS.md) | Local model notes |
| [CLINE_LOCAL_SETUP.md](configs/CLINE_LOCAL_SETUP.md) | Cline local mode |
| [AIDER_LOCAL_SETUP.md](configs/AIDER_LOCAL_SETUP.md) | Aider local mode |
| [PROVIDER_KEYS_SETUP.md](configs/PROVIDER_KEYS_SETUP.md) | Paid provider keys |
| [TOOL_ORCHESTRATION.md](configs/TOOL_ORCHESTRATION.md) | Tool orchestration |
| [VSCODE_WORKFLOW.md](configs/VSCODE_WORKFLOW.md) | VS Code workflow |
| [FIRST_REAL_REPO_CHECKLIST.md](configs/FIRST_REAL_REPO_CHECKLIST.md) | First real repo checklist |
| [RECOVERY_GUIDE.md](configs/RECOVERY_GUIDE.md) | Recovery guide |

There are around 21 documents in `configs/` in total; the table above lists the
common entry points.

## Troubleshooting

**Ollama API is not responding.** Make sure Ollama is installed and the service
is up. Start it manually with `ollama serve`, or run
`scripts\start-local-model-stack.ps1`, then re-check
`http://127.0.0.1:11434/api/tags`.

**The required model is missing.** Several scripts require
`qwen2.5-coder:14b`. Pull it with:

```powershell
ollama pull qwen2.5-coder:14b
```

**A script cannot find prompts, configs, or `free-claude-code`.** Most scripts
expect the toolkit at `C:\ai-agent-tools`. Clone or move it there, or adjust the
`$Root` path inside the script you are running.

For deeper issues, run `scripts\doctor-local-ai.ps1` or
`scripts\make-diagnostic-bundle.ps1` and read the generated report under
`reports\`.

## Contributing

This project follows a conservative, human-reviewed AI workflow. Before
proposing changes, read [AGENTS.md](AGENTS.md) and
[CONTRIBUTING.md](CONTRIBUTING.md). In short:

1. Fork the repository.
2. Create a feature branch.
3. Make a small, reviewable change.
4. Validate with `scripts\doctor-local-ai.ps1` and any checks relevant to your
   change.
5. Open a pull request.

Never commit secrets, provider keys, or filled `.env` files.

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Acknowledgments

- [Ollama](https://ollama.com/) — local model runtime
- [Cline](https://github.com/cline/cline) — VS Code agent extension
- [Aider](https://github.com/Aider-AI/aider) — Git-aware terminal editing
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) — autonomous development experiments
- [Streamlit](https://streamlit.io/) — dashboard UI
