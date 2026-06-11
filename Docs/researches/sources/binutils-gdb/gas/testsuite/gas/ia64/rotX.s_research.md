# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/rotX.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/rotX.s`
Purpose: directive test for rotating register declarations with `.rotr`, `.rotp`, and `.rotf`, including odd bounds like negative and symbolic extents. Dependencies/integration: validates parser acceptance/range checking for rotating register windows after `.regstk`. Risks/study notes: likely intentionally malformed in places (`b[-8]`, `f[x]`) to test diagnostics.
