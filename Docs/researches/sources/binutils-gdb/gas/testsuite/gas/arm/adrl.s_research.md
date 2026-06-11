# Research: sources/binutils-gdb/gas/testsuite/gas/arm/adrl.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/adrl.s`
Purpose: `ADRL` pseudo-op expansion over long distances and local/global labels. Important symbols/config: multiple forward/backward refs `1b/1f/2b/2f`, `adrEQl`, symbol `X`, large `.space`. Dependencies: multi-instruction address pseudo expansion and label arithmetic. Integration role: regression for long-range address materialization. Risks/study: spacing is crafted to force wide expansions.
