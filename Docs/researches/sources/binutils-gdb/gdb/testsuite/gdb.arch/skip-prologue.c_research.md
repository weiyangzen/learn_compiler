# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/skip-prologue.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/skip-prologue.c`
Purpose: C-only skip-prologue testcase with marker labels emitted via inline asm. Important symbols are `f1_prologue_end` through `f4_prologue_end`; integration role is giving the test harness explicit ground truth for where GDB should consider each prologue finished, including call-through wrappers.
