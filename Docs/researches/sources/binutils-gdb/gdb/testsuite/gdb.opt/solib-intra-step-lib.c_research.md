# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/solib-intra-step-lib.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/solib-intra-step-lib.c`
Shared-library side of an intra-solib stepping testcase. `shlib_first` calls `shlib_second`, which aborts, and comments mark “retry”/“hit” lines for step behavior. Depends on `abort`. Study note: line comments are likely consumed by the harness, so edits are line-sensitive.
