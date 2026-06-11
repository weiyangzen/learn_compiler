# Research: sources/babeltrace/m4/ae_in_git_repo.m4

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/m4/ae_in_git_repo.m4`
- Purpose: caches a yes/no probe for “building from git” by checking for `$srcdir/bootstrap`. Exposes `AE_IF_IN_GIT_REPO(ACTION-IF-TRUE, ACTION-IF-FALSE)`.
- Dependencies/integration: standard Autoconf cache flow via `AC_CACHE_VAL` and `AS_IF`; intended to branch configure-time behavior for repo vs dist tarball builds.
- Risks/study notes: heuristic is intentionally simple and tied to repository layout; moving or distributing `bootstrap` changes semantics.
