# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/break-idempotent.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-idempotent.c`
Purpose: repeated-call workload for verifying breakpoint insertion/removal idempotence under heavy reuse. Important symbols are `global`, `cond_global`, `foo`, `bar`, and `test`; the `for` loop runs `test()` 1000 times to make races or duplicate state visible.
