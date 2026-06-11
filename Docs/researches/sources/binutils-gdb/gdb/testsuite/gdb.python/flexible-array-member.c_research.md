# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/flexible-array-member.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/flexible-array-member.c`
Flexible/zero-length-array testcase for Python type APIs. Defines `struct no_size`, `struct zero_size`, and `struct zero_size_only`, allocates extra trailing storage, fills several items, then hits `break_here()`. Depends on `malloc`. Study focus is debugger representation of C99 flexible members vs GNU zero-sized arrays, including degenerate “array only” structs.
