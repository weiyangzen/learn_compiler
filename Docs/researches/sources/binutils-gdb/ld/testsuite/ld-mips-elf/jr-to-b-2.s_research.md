# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr-to-b-2.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr-to-b-2.s`
Purpose: Same as above but target `s` is MIPS16. Important symbols/config: `.set mips16` for `s`, nomips16 PIC caller `t`. Integration/risk/study: mode bit should inhibit unsafe simplification.
