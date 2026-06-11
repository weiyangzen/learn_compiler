# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bg-exec-sigint-bp-cond.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bg-exec-sigint-bp-cond.c`
Purpose: background execution testcase with repeated calls to `foo` inside a loop. Important symbols are `global`, `foo`, and loop index `i`; integration role is to give GDB many breakpoint hits while handling background SIGINT and conditions.
