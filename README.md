# skill-sync

> **This repo is retired.** Use [publish-skill](https://github.com/wan-huiyan/publish-skill) 2.7.0 or later. It has the version checklist, a "last verified against version X" line and a read-only drift report. Instead of copying files and pushing them, keep one copy: clone your skill's repo and link the folder that holds SKILL.md into `~/.claude/skills/`. Install in Claude Code:
>
> ```
> /plugin marketplace add wan-huiyan/publish-skill
> /plugin install publish-skill@wan-huiyan-publish-skill
> ```

[![GitHub release](https://img.shields.io/github/v/release/wan-huiyan/skill-sync)](https://github.com/wan-huiyan/skill-sync/releases) [![Claude Code](https://img.shields.io/badge/Claude_Code-skill-orange)](https://claude.com/claude-code) [![license](https://img.shields.io/github/license/wan-huiyan/skill-sync)](LICENSE) [![last commit](https://img.shields.io/github/last-commit/wan-huiyan/skill-sync)](https://github.com/wan-huiyan/skill-sync/commits)

After improving skills locally across multiple sessions, pushing changes back to GitHub means cloning, diffing, and copying files for every skill. This skill automates that for your entire published portfolio at once.

## Quick Start

```
You: /skill-sync
Claude: Scanning 18 registered skills...

Skill                    Repo                              Type      Status
---
causal-impact-campaign   wan-huiyan/causal-impact-campaign  authored  IN SYNC
permutation-validation   wan-huiyan/permutation-validation  authored  DIRTY (SKILL.md)
forked-skill             wan-huiyan/forked-skill            fork      IN SYNC

You: /skill-sync push permutation-validation
Claude: Cloning wan-huiyan/permutation-validation...
        Copying SKILL.md...
        Committed and pushed: "docs: sync permutation-validation from local skill updates"
```

## Why a Claude Code Skill?

The sync workflow involves cloning repos, diffing tracked files, copying to correct paths (root AND nested `skills/` copy), checking the version bump checklist, and pushing — across every dirty skill at once. Claude also handles the judgment calls: which files to track, whether a diff is meaningful, and whether a version bump is needed before pushing. A shell script can clone and copy; it can't read a SKILL.md and decide whether the version number needs bumping.

## Installation

**Claude Code (plugin install — recommended):**
```bash
# Add the marketplace, then install the plugin
claude plugin marketplace add wan-huiyan/skill-sync
claude plugin install skill-sync@wan-huiyan-skill-sync
```

**Claude Code (git clone):**
```bash
git clone --depth 1 https://github.com/wan-huiyan/skill-sync.git /tmp/skill-sync
mkdir -p ~/.claude/skills && cp -R /tmp/skill-sync/plugins/skill-sync ~/.claude/skills/skill-sync
```

**Cursor** (2.4+):
```bash
# Per-project rule (most reliable)
mkdir -p .cursor/rules
# Copy plugins/skill-sync/SKILL.md content into .cursor/rules/skill-sync.mdc with alwaysApply: true

# Or via npx skills CLI
npx skills add wan-huiyan/skill-sync --global
```

## What You Get

| Command | What it does |
|---|---|
| `/skill-sync` | Scan all registered skills, show sync status table |
| `/skill-sync init` | Populate registry by matching `gh repo list` against local `~/.claude/skills/` |
| `/skill-sync push` | Push all dirty authored skills to their GitHub repos |
| `/skill-sync push <name>` | Push a single skill |

## How It Works

1. **Registry** (`~/.claude/skill-sync-registry.json`) maps local skill directories to GitHub repos
2. **Init** scans your GitHub repos via `gh repo list`, matches against installed skills, detects forks vs authored
3. **Status** clones each repo to `/tmp`, diffs tracked files against local copies
4. **Push** copies local files to cloned repo, commits, pushes, cleans up

## Companion Skills

- **[publish-skill](https://github.com/wan-huiyan/publish-skill)** — First-time publishing (repo creation, README, screenshots, awesome-list). After publishing, run `/skill-sync init` to register.
- **[schliff](https://github.com/Zandereins/schliff)** — Score and improve skill quality before syncing.
- **[skill-anonymizer](https://github.com/wan-huiyan/skill-anonymizer)** — Scan for client-identifying data before pushing. New content added locally may introduce client names, amounts, or domain-specific details.
- **[data-provenance-verifier](https://github.com/wan-huiyan/data-provenance-verifier)** — Verify any new data files have provenance documentation before pushing.

## Key Design Decisions

- **Registry over auto-detection**: A JSON registry is explicit and editable, vs scanning `.git/config` or `plugin.json` which may be stale or missing
- **Clone-copy-push over local git**: Skills installed via `git clone` may have dirty working trees, detached HEADs, or stale remotes. Cloning fresh to `/tmp` avoids all git state issues
- **Authored vs fork distinction**: Forks get a warning ("consider opening an upstream PR") instead of silent pushes that diverge from upstream
- **Version bump checklist absorbed from publish-skill**: Keeps all update-related guidance in one place instead of split across two skills

## Limitations

- Requires `gh` CLI authenticated with push access to your repos
- Does not auto-detect new skills — run `/skill-sync init` after using `/publish-skill`
- Does not merge: push copies your local files over a fresh clone, so a change that exists only on GitHub is overwritten without warning. Read the diff before you push
- Push goes straight to `main`, so it fails on a repo with a protected branch
- Registry is per-machine — not synced across devices

## Dependencies

- **Required:** `gh` CLI (GitHub CLI) — for repo listing, cloning, pushing
- **Required:** `git` — for clone, diff, commit, push operations
- **Optional:** `jq` — for registry JSON manipulation (falls back to Python)

<details>
<summary>Quality Checklist</summary>

- [x] Detects all skills with matching GitHub repos
- [x] Distinguishes authored vs forked skills
- [x] Shows per-file diff status (not just "dirty")
- [x] Copies to both root and `skills/{name}/` paths in repo
- [x] Includes version bump checklist for major updates
- [x] Warns about upstream PRs for forked skills
- [x] Cleans up `/tmp` clones after operations
</details>

## Related Skills

- [publish-skill](https://github.com/wan-huiyan/publish-skill) — First-time skill publishing (skill-sync is its companion for ongoing maintenance)
- [schliff](https://github.com/Zandereins/schliff) — Score and improve skill quality before syncing
- [skill-anonymizer](https://github.com/wan-huiyan/skill-anonymizer) — Scan for client-identifying data before pushing updates
- [data-provenance-verifier](https://github.com/wan-huiyan/data-provenance-verifier) — Verify data files have provenance documentation

## Version History

| Version | Date | Changes |
|---|---|---|
| 1.3.0 | 2026-08-06 | **Doc ↔ reality drift** — a second drift axis: `IN SYNC` only means local matches repo, and both go stale together when the platform a skill *documents* moves. Adds the optional `documents_external_surface` registry field, a re-verify procedure, and a `Last verified against <version>` stamp surfaced in the status table. Also: negative-control the stale-version grep (an empty result and a broken pattern are indistinguishable), and prefer release-on-`VERSION`-bump over the hand-cut `gh release create` that lets the version badge fall behind the manifest. |
| 1.2.0 | 2026-06-01 | Canonical `plugins/<name>/` layout; `validate` and `backfill-tests` commands; "when NOT to sync — same name but divergent on purpose" guidance; automated test suite + CI |
| 1.1.0 | 2026-04-02 | Initial release: init, status, push commands. Registry format. Version bump checklist absorbed from publish-skill. |

<sub>Earlier rows previously listed the initial release as 1.0.0; it shipped as tag `v1.1.0`, and 1.2.0 was missing entirely. Corrected 2026-08-06.</sub>

## License

MIT
