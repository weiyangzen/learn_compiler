# Research: sources/binutils-gdb/gas/testsuite/gas/arm/abs12.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/abs12.s`
Purpose: ARM relocation/range test for 12-bit absolute offsets in `ldr`. Important symbols/config: references to `global` and `local` with `+12` and `+0x100000`. Dependencies: ARM literal/offset relocation handling for absolute expressions. Integration role: checks which symbol-plus-constant forms become relocations vs direct encodings. Risks/study: local label placement at end distinguishes defined/undefined symbol handling.
