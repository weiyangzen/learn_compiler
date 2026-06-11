# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard1.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard1.s`
Purpose: load-hazard case where the loaded register `%1` is used as a source by the immediately following `add`. Dependencies/integration: same warning-focused hazard checker as the other `hazard*` files. Risks/study notes: differs from `hazard0` by reusing the target as a source rather than destination.
