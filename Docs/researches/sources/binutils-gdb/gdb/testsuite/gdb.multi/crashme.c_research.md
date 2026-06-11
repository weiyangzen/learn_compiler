# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/crashme.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/crashme.c`
Intentional crash target used by exec/follow tests. `main` prints a line at a marked breakpoint and then dereferences `NULL` via `*foo`. Depends on `stdio`. Study note: deterministic crash after a pre-crash stop is the whole value here.
