# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-intermix-2.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-intermix-2.s`
Purpose: Massive provider file defining the many `m32_*`, `m16_*`, stub, and helper functions used by the intermix test. Important symbols/config: alternating `.set nomips16`/`.set mips16`, many `.mips16.fn.*` and `.mips16.call.*` stubs, functions `f32` and `f16`. Integration/risk/study: this is the suite’s ABI encyclopedia; the repetitive structure intentionally spans many return/argument combinations rather than implementing real algorithms.
