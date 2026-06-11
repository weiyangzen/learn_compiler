# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/with.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/with.c`
Single-file variant of the same `struct S`/`g_s` scenario, except `inc()` is `static`. It gives the debugger the same object graph without cross-TU symbol lookup. Useful for comparing single-object and multi-object expression resolution behavior.
