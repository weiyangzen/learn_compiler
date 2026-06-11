# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/bp-thread-specific.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/bp-thread-specific.c`
Minimal thread-specific-breakpoint target despite having no threads itself; it just provides `foo` and `main`. No dependencies. Integration role is giving a stable symbol name and call site while multi-inferior/thread-specific logic is exercised elsewhere in the harness.
