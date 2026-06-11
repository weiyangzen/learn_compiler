# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/large-frame-1.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/large-frame-1.c`
Provides noinline `blah(int *a)` with an empty asm memory barrier and `main` that calls `func()`. Integration role is one side of a large-stack-frame test; the asm keeps stack object `a` live for debug/unwind purposes.
