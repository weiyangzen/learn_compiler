# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/del-pending-thread-bp-lib.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/del-pending-thread-bp-lib.c`
Purpose: tiny DSO supplying a symbol for pending thread breakpoint tests. Important symbols: global `global_var`, exported `foo(int)` writing it. Integration role: dynamic load/unload gives GDB a late-appearing function target. Risk is low.
