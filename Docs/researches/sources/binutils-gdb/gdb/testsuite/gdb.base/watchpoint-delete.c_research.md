# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-delete.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-delete.c`
Simple local-variable watch/delete fixture: `func` creates `volatile int x`, increments it at `/* break-here */`, then increments again. It provides a stable point to create and then delete a watchpoint while the variable is still in scope. Risk is minimal.
