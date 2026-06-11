# Research: sources/binutils-gdb/gdb/check-include-guards.py

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/check-include-guards.py`
- Purpose: pre-commit/manual script that validates and optionally rewrites header include guards to match repository-relative file names.
- Important symbols/configuration:
  - `DEF`, `OLDDEF`: recognize modern `#ifndef` and older `#if !defined(...)` styles.
  - `EXCLUDED`: glob patterns skipped from checking.
  - `skip_comments_and_blanks`: skips leading block comments and blank lines before the guard.
  - `check_header`: computes expected symbol by uppercasing path and mapping `-`, `.`, `/` to `_`; validates first guard, matching `#define`, and final `#endif`.
  - `--update`: enables in-place rewrites instead of failing.
- Dependencies: Python stdlib only (`fnmatch`, `re`, `sys`, typing).
- Integration role: enforces a consistent header-guard convention across the source tree.
- Risks:
  - Assumes headers start with `/* ... */`; other comment styles or unusual prologues fail.
  - Exits on first failure, so bulk cleanup feedback is one-file-at-a-time unless using `--update`.
  - Only checks the outer guard shape, not duplicate/inner guard misuse.
- Study notes: expected guard names are purely path-derived, so repository moves/renames imply guard updates.
