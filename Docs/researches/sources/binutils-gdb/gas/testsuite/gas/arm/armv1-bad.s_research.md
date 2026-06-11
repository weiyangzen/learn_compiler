# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv1-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv1-bad.s`
Purpose: invalid ARMv1 syntax/feature use. Important symbols/config: illegal `str =imm`, `ldr {r1}`, `cmpl`, `strh`, and bad block-transfer forms. Dependencies: strict old-ISA feature gating and syntax validation. Integration role: ensures unsupported later features are rejected on ARMv1. Risks/study: comments identify the one valid contrast case.
