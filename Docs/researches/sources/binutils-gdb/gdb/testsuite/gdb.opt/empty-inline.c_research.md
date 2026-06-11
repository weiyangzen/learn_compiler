# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/empty-inline.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/empty-inline.c`
C analogue for empty/small inline handling. `test0` and `test1` contain `asm("")` anchors to preserve line table entries, and `main` calls them twice on separate lines before returning. Depends on `attributes.h` and GNU inline/asm behavior. Line sensitivity is the main risk.
