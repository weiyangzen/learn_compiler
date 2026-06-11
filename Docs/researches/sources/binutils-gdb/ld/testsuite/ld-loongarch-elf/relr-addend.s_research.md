# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-addend.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-addend.s`
Purpose: DT_RELR coverage with relative pointers that also have non-pointer neighboring addends. Important symbols/config: `x`, `y`, `px`, `py`, GOT loads in `_start`. Integration/risk/study: checks that relative relocation packing and addend handling stay correct for both `.quad sym` data and GOT references.
