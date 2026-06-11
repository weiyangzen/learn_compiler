# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-cond-gone.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-cond-gone.c`
Pairs with the stripped helper above: `main` calls `jumper(func)`, and `func` mutates a local `volatile int c` with a marked `watchpoint-here` assignment. Integration role is testing a watchpoint condition when code/symbol provenance changes across objects. Risk is scope disappearance of the watched local after indirect control transfer.
