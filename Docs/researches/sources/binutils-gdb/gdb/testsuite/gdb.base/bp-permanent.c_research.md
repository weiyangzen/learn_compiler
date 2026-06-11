# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bp-permanent.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-permanent.c`
Purpose: permanent-breakpoint testcase that copies instruction bytes around a chosen NOP slot and exercises normal hits, disabled hits, `next`, and signal cases. Important globals are `buffer`, `addr_bp`, `addr_after_bp`, and `counter`; study note is the `NOP` macro is target-specific so breakpoint-size assumptions remain valid.
