# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arch7ar-mp.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7ar-mp.s`
Purpose: ARMv7-A/R MP extension coverage for `pldw`. Important symbols/config: ARM and Thumb forms with register, immediate, negative, PC-relative, and shifted-register addressing. Dependencies: MP extension opcode availability and address-mode parser. Integration role: verifies prefetch-for-write syntax across modes. Risks/study: negative range differs between ARM and Thumb.
