# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-before-fork.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-before-fork.c`
Minimal fork/watchpoint target where `volatile int global_var` is changed before `fork()`. This isolates debugger behavior when a watchpoint is armed before process duplication. Dependencies are POSIX `fork`; the main study point is parent/child duplication of watched state.
