# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-display-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-display-lib.c`
Purpose: library side for variable-display tests across DSOs. It defines globals `a_global`, optional `b_global` controlled by `NO_B_GLOBAL`, `c_global`, and `foo()` summing the available globals. Study note: conditional compilation lets tests exercise symbol disappearance without changing call structure.
