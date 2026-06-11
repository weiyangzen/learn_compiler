# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-size-overlap.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-size-overlap.c`
Purpose: symbol-size overlap testcase for function name resolution. Inline asm emits `main`, an overlapping `inner`, and local label `.Lfunc`, then uses `.size` to bound `inner` and later `main`; `trap` provides an `int3` stop. Integration role is to verify GDB respects symbol sizes when addresses fall in overlapping regions. Risk/study note: symbol table metadata, not control flow, is the thing under test.
