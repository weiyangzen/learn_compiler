# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/new-ui-bp-deleted.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/new-ui-bp-deleted.c`
Tiny program for breakpoint deletion behavior with the “new UI” MI tests. Only symbols are `foo` and `main`, with `main` storing `foo()` into `res` before returning. No dependencies. Integration role is to offer a stable callable symbol and return path for breakpoint lifecycle tests.
