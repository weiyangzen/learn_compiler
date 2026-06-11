# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-frame-inline.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-frame-inline.c`
Inline-frame test with always-inlined `f`, noinline `g`, and global volatile `v`. The comments explain the first increment is a stub line so GDB treats the PC as already inside the inlined body; the main risk and study point is line-table sensitivity around inlined code.
