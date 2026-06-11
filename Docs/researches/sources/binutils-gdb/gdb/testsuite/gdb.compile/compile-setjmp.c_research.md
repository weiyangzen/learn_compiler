# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-setjmp.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-setjmp.c`
Companion baseline defining `static int done` and empty `main`. Its only purpose is to supply the `done` symbol that the injected helper mutates after `longjmp`. No runtime complexity.
