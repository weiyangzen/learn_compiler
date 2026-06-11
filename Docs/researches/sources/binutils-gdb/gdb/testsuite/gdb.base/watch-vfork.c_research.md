# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-vfork.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-vfork.c`
`vfork()` watchpoint target where the parent stores `global = &pid` and the child `_exit(0)`. The shared-address-space semantics of `vfork` make this a stricter case than `fork` for watchpoint reinsertion and event ordering. Dependencies are POSIX; risk is platform-specific `vfork` behavior.
