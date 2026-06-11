# Research: sources/binutils-gdb/gas/testsuite/gas/arm/adr.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/adr.s`
Purpose: `ADR` pseudo-op range/condition test. Important symbols/config: `adrhi pc, . - 0x2ffffff8`. Dependencies: pseudo-op lowering and large negative PC-relative computation. Integration role: exercises rare destination `pc` plus condition code on ADR. Risks/study: edge is range/encoding selection, not control flow.
