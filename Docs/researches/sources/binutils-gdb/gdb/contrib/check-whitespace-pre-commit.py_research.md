# Research: sources/binutils-gdb/gdb/contrib/check-whitespace-pre-commit.py

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/check-whitespace-pre-commit.py`
- Pre-commit whitespace checker that splits files into “clean” vs “other” paths and applies different Git whitespace checks.
- Important symbols: `re_clean` regex; “other” files use `git diff --staged --check`, while “clean” files use `git diff-index --cached --check` against the null tree from `git hash-object -t tree /dev/null`.
- Dependencies/integration: Git subprocesses only. Study note: the split exists because selected paths/extensions likely want full staged-content checking independent of merge-base context; risk is policy encoded in one regex.
