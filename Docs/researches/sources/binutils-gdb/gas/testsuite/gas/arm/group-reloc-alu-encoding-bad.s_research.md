# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu-encoding-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-alu-encoding-bad.s`
Purpose: negative encoding-range test for ALU group relocations. Important symbols/config: macro emits `#:pc_g0/g1/g2`, `#:sb_g0/g1/g2` and `_nc` variants on `add/adds` with offsets `±0x11001`. Dependencies: ARM group relocation parsing and immediate-range encoding limits. Integration role: ensures oversized addends fail at encoding stage. Risks/study: local vs external symbol variants test both resolution paths.
