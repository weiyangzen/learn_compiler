# Research: sources/binutils-gdb/ld/testsuite/ld-sh/adjsw8.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/adjsw8.s`
Purpose: SH switch/jump-table style adjustment test. It encodes byte deltas from `L0` to `L1/L2/L3`, uses `.uses` on `L1`/`L2`, performs `jmp @r1`, and stores target address in a literal pool. Integration role: exercises linker relaxation/adjustment of switch-table offsets when code layout changes. Risk: label-delta tables are layout-sensitive.
