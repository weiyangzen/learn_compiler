# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-solib-shr.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-solib-shr.c`
Shared-library side of a watchpoint test: global `int g` and exported `foo(int i)` storing into it. It is meant to be loaded dynamically by another test so GDB can watch data touched inside a solib. ABI-wise, the global/exported symbol pair is the whole point.
