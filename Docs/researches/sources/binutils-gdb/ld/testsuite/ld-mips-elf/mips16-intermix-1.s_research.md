# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-intermix-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-intermix-1.s`
Purpose: Large mixed-mode caller exercising many signatures between MIPS32 and MIPS16 functions. Important symbols/config: `_start`, repeated calls to `m32_*`, `m16_*`, `f32`, `f16`, double-precision register handling. Integration/risk/study: this is the driver for the intermix suite; call ABI, stub insertion, and return-value marshalling all matter.
