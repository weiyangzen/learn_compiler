# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-cond-infcall.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-cond-infcall.c`
Tiny conditional-watchpoint target with `volatile int var`, helper `return_1()`, and two increments marked `watchpoint-stop` and `break-at-exit`. Integration role is testing a watchpoint condition that may trigger inferior calls during watchpoint evaluation. Risk is not in the program itself but in debugger reentrancy around the condition.
