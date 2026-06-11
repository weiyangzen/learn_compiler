# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/lookup2.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/lookup2.c`
Second CU for lookup tests. It redeclares the same type names but with different fields/enumerators, defines corresponding globals, references external `function`, and supplies `main()`. This depends on `lookup1.c` at link time. Study point is API behavior when same-named tags/typedefs exist in different compilation units.
