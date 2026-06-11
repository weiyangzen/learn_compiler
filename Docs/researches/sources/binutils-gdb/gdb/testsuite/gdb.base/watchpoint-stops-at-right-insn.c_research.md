# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-stops-at-right-insn.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-stops-at-right-insn.c`
Two calls to `set_global(int)` write a `volatile int global`, giving a clean function-call boundary around watched writes. The point is to confirm GDB reports the stop at the exact triggering instruction/call site rather than late. Study note: `volatile` reduces store elision/reordering risk.
