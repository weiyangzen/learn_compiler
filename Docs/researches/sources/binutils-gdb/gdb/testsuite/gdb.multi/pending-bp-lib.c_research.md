# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp-lib.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp-lib.c`
Shared library used by pending-breakpoint tests. Global `global_var` is mutated by exported `foo(int arg)`. No dependencies. Study note: mutation provides an observable side effect when breakpoint-triggered calls happen.
