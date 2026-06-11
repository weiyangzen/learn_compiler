# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type-b.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type-b.c`
Second TU for the enum-type comparison test. It defines global `enum e e2` and `func()` returning `e2`. Depends on the shared header. Study note: separate CUs with identical enum declarations are useful for type equality/comparison API tests.
