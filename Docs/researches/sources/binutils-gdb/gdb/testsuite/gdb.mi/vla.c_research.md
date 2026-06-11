# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/vla.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/vla.c`
Variable-length-array testcase for MI/local-variable display. `func(int n)` declares `int vla[n]`, fills it, and returns at the marked `vla-filled` line; `main` calls `func(5)`. No dependencies. Study note: VLA debug info and frame layout are the real targets.
