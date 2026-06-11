# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bg-execution-repeat.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bg-execution-repeat.c`
Purpose: background execution repeat testcase that hits `foo`, waits on a volatile flag, then hits `foo` again. Important symbol is `do_wait`; study note is that the wait loop is deliberately externally controllable by the debugger/harness.
