# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-small-func.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-small-func.c`
Small-header-inline testcase driver. `main` contains three commented source positions around a call to `callee()`. Depends on `inline-small-func.h`. Study note: almost all interesting behavior lives in the header’s inline definition and resulting line tables.
