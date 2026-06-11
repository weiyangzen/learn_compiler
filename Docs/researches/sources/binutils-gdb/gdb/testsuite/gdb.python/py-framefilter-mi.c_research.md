# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-mi.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-mi.c`
Deep call-stack and locals fixture for MI frame-filter tests. It creates recursive `funca`/`funcb` activity, heap allocations via `malloc`, nested scopes in `end_func`, and a backtrace endpoint comment; it gives MI variable/frame display plenty of material.
