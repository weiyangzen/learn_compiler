# Research: sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16.s`
Purpose: umbrella include file for BF16 tests. Important symbols/config: `.include "bfloat16-neon.s"` and `.include "bfloat16-non-neon.s"`. Dependencies: include processing and relative file resolution. Integration role: assembles combined BF16 coverage under one manifest entry. Risks/study: no direct instructions here; value is composition.
