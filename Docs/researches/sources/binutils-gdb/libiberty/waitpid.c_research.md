# Research: sources/binutils-gdb/libiberty/waitpid.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/waitpid.c`
- Purpose: fallback `waitpid` wrapper around plain `wait`.
- Important symbols/config: loops until `wait` returns the requested `pid` or `-1`; on MinGW, `wait` is mapped to `_cwait`.
- Dependencies/integration/risks/study notes: depends on wait headers/types and ignores the `options` argument entirely. It can consume statuses from unrelated children while searching for the target PID, so it is only a rough compatibility substitute.
