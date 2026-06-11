# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search-lib1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search-lib1.c`
Purpose: first shared library in a mutually-calling pair used for solib search-path tests. It exports `lib1_array/lib1_size`, `lib1_func1()` calling `lib2_func2()`, optional `lib1_spacer()` under `RIGHT` to shift relative addresses, and `lib1_func3()` calling `lib2_func4()`. Study note: the `RIGHT` conditional intentionally makes “wrong library picked” detectable in backtraces and symbol offsets.
