# skills

A repository of [agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) installable via `gh skill`.

## About

Each skill lives under `skills/<skill-name>/` with a `SKILL.md` and any supporting files. The skills are designed primarily for [Claude Code](https://claude.ai/claude-code), but the layout follows the standard agent skill spec.

## Installation

Install a skill at user scope (available across all projects):

```
gh skill install tk0miya/skills <skill-name> --agent claude-code --scope user
```

Or at project scope (writes into the current repo's `.claude/skills/`):

```
gh skill install tk0miya/skills <skill-name> --agent claude-code --scope project
```

## Skills

### init-go-project

Automates the initial setup of a Go project.

Sets up the following automatically:

- `go.mod` with a patch-level `go` directive, and the development tools (golangci-lint, gofumpt,
  govulncheck) declared as `tool` directives so that a fresh checkout needs nothing installed but Go
- Makefile, golangci-lint and `.gitignore` configuration
- Go-specific GitHub Actions workflows (CI, and a weekly one that raises the development tools and
  opens a pull request) and Dependabot config (gomod)
- Claude Code hooks tailored for Go (pre-commit checks)
- GitHub repository creation

It inspects the current directory and skips whatever is already done, so it also works on a project
that is partly set up. It does not scaffold an application: it writes a single placeholder package,
leaving the project free to grow into either a command or a library.

Delegates the language-agnostic GitHub setup to `setup-github-workflows` and the general
development workflow hooks to `setup-dev-workflow-hooks`, both of which must also be installed.
Locks the actions used by the workflows in `.github/workflows/actions.lock`, which requires the
[gh-actions-lock](https://github.com/github/gh-actions-lock) extension.

### init-ruby-project

Automates the initial setup of a Ruby project.

Run it in the project directory. Sets up the following automatically:

- Gemfile (and gemspec for a gem)
- RuboCop / Steep configuration files
- Ruby-specific GitHub Actions workflows (CI, rbs_collection, release) and Dependabot config (bundler)
- Claude Code hooks tailored for Ruby (rbs-inline, pre-commit checks, sig protection)
- GitHub repository creation

It inspects the current directory and skips whatever is already done, so it also works on a
project that is partly set up. It does not scaffold: run `bundle gem` yourself first for a gem.

Delegates the language-agnostic GitHub setup to `setup-github-workflows` and the general
development workflow hooks to `setup-dev-workflow-hooks`, both of which must also be installed.
Locks the actions used by the workflows in `.github/workflows/actions.lock`, which requires the
[gh-actions-lock](https://github.com/github/gh-actions-lock) extension.

### init-typescript-project

Automates the initial setup of a TypeScript project.

Sets up the following automatically:

- Scaffolding, tsconfig / Biome / Vitest configuration files
- TypeScript-specific GitHub Actions workflows (CI, biome-migrate) and Dependabot config (npm)
- Claude Code hooks tailored for TypeScript (pre-commit checks)
- GitHub repository creation

Delegates the language-agnostic GitHub setup to `setup-github-workflows` and the general
development workflow hooks to `setup-dev-workflow-hooks`, both of which must also be installed.
Locks the actions used by the workflows in `.github/workflows/actions.lock`, which requires the
[gh-actions-lock](https://github.com/github/gh-actions-lock) extension.

### setup-dev-workflow-hooks

Installs Claude Code hooks for general development workflow (self-review, etc.). The
self-review hook holds back the first commit of a change-set until the changes have been
reviewed.

### self-review

Single source of truth for code-review perspectives. Just before committing, it reviews the changes about to be committed against a common checklist plus perspectives selected from the project's stack and the files being changed (e.g. RSpec for Ruby, or CLAUDE.md), loaded additively. Findings come back graded — a defect with one sentence on what breaks if it is left, a judgement call with the options instead of a verdict — each tagged with the perspective it came from. Reviews stop after three rounds on the same commit, so a review and a fix that keep talking past each other end up with the user rather than looping; updating that commit starts a fresh count. Findings are appended to `.git/self-review-log.jsonl`, which stays local to the clone and is never committed. Add a perspective by dropping a `references/<name>.md` into the skill and adding a row to the selection table in `references/review.md`.

### setup-github-workflows

Sets up language-agnostic GitHub Actions workflows (workflow-lint, auto-merge or its scheduled equivalent for private repositories, Dependabot auto-label), their `actions.lock` entries, the `github-actions` Dependabot update config (merged into an existing `dependabot.yml` if present), branch protection, and the project-wide GitHub App credentials for a repository. Run it once per repository, right after creating and pushing it. Requires the [gh-actions-lock](https://github.com/github/gh-actions-lock) extension.

This is the single source of truth for that setup: the `init-*` skills delegate to it rather than setting it up themselves. Each side registers its own status checks into the same `main` ruleset, which is created by whichever call reaches it first.
