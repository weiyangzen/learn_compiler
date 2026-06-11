# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-follow-child-exec.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-follow-child-exec.c`
Purpose: tests following a `vfork` child that immediately `exec`s, when the `vfork` happens inside a thread. Important symbols: `program_name`, thread function `f`, `vfork`, `execl`. Dependencies/role: `pthread` plus `vfork`; post-exec path is guarded with `argc > 1`. Risks/study notes: using `vfork` in multithreaded code is intentionally test-oriented and not a production pattern.
