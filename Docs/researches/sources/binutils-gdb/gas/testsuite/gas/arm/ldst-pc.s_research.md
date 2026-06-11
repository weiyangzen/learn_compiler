# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldst-pc.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldst-pc.s`
Purpose: load/store with `pc` as base register. Important symbols/config: `ldr/ldrb/ldrd/ldrh/ldrsb/ldrsh`, `pld/pli`, and corresponding stores using `pc`. Dependencies: operand legality and encoding for `pc`-relative register-indexed forms. Integration role: acceptance/diagnostic boundary test for PC as base. Risks/study: unusual because some forms are architecturally dubious but still parse/encode.
