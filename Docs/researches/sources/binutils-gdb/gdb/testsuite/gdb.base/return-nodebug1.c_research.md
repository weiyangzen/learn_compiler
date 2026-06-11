# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/return-nodebug1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return-nodebug1.c`
Purpose: callee side of the no-debug return-value test. It defines `func()` returning literal `31` as macro-selected `TYPE`, pairing with `return-nodebug.c` to check whether GDB can reason about return values without debug info in one half. Risk/study note: coverage comes from compiling this file under multiple macro configurations.
