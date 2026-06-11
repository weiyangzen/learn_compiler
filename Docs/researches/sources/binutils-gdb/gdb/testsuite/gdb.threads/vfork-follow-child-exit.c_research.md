# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-follow-child-exit.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-follow-child-exit.c`
Purpose: sibling test where the `vfork` child exits instead of execing. Important symbols: thread function `f`, `vfork`, `_exit(0)`. Dependencies/role: minimal threaded `vfork` case for follow-child/follow-parent debugger policy tests. Risks/study notes: same multithreaded `vfork` caveat as above.
