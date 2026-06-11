# Research: sources/binutils-gdb/gdb/contrib/license-check-new-files.sh

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/license-check-new-files.sh`
- License-audit utility for newly added files between two commits, restricted by default to GDB-owned subtrees.
- Important symbols: `COMMON_LICENSES`, `DEFAULT_SCAN_DIRS`, GitPython `Repo`, scancode `api.get_licenses`, commit diff filtering with `iter_change_type("A")`, `--skip` and `--paths`.
- Dependencies/integration: Python, GitPython, scancode-toolkit, Git repo discovery by walking parents. Risks: broad exception handling, path construction is a bit awkward, and scanning may report files removed after addition as “no longer in repo?”.
