# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu.s`
Purpose: positive ALU group relocation coverage. Important symbols/config: macros emit `pc_g0/g1/g2`, `_nc`, `sb_g0/g1/g2` on `add/adds` with positive and negative offsets; comment notes negative offsets switch to SUB(S). Dependencies: group relocation parser and pseudo opcode selection. Integration role: linker/ABI-related test for split-addend reloc syntax. Risks/study: comments explain automatic SUB conversion.
