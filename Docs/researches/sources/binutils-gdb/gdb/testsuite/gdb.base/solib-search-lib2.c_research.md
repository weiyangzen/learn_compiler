# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search-lib2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search-lib2.c`
Purpose: second library in the search-path test pair. It mirrors lib1 with `lib2_array/lib2_size`, `lib2_func2()` calling back into `lib1_func3()`, optional `lib2_spacer()` under `RIGHT`, and `lib2_func4()` calling `break_here()`. Study note: cross-library recursion creates a backtrace that is sensitive to choosing the correct DSO build.
