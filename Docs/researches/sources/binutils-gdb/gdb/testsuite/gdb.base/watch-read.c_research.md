# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch-read.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-read.c`
Infinite loop alternating a read from `volatile int global` and a write back, with explicit `/* read line */` and `/* write line */` anchors. It supports read-watchpoint or access-watchpoint testing where the debugger must distinguish reads from writes. Risk is high runtime churn; the test relies on debugger interruption.
