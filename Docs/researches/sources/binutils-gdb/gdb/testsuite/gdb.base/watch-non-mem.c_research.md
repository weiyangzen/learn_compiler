# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-non-mem.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-non-mem.c`
Three consecutive increments of `global` in `main` provide a simple non-memory-expression watchpoint baseline. There are no helper functions or platform dependencies. Study note: this is intentionally sparse so the debugger expression machinery, not source complexity, is under test.
