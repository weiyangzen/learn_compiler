# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad-2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad-2.s`
Purpose: negative IT-block behavior around section changes. Important symbols/config: explicit `itt eq`, section switch, `itt ne` in second section. Dependencies: IT state tracking and section legality checks. Integration role: ensures malformed/incomplete IT contexts are diagnosed. Risks/study: likely about dangling IT in first section.
