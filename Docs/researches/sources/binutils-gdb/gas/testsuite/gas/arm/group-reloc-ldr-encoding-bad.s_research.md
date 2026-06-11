# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr-encoding-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldr-encoding-bad.s`
Purpose: negative encoding-range test for LDR/STR/LDRB/STRB group relocations. Important symbols/config: macros use `pc_g0/g1/g2` and `sb_g0/g1/g2` with `±4096`. Dependencies: 12-bit offset limit enforcement. Integration role: ensures magnitude overflow is rejected for both external and local symbols. Risks/study: comments clearly state the architectural limit.
