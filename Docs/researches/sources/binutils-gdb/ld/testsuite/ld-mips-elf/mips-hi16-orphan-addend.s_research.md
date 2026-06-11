# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips-hi16-orphan-addend.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips-hi16-orphan-addend.s`
Purpose: Regression test for orphaned HI16-like relocations with large addends across normal, DTPREL, and TPREL forms. Important symbols/config: `fun1`, `fun2`, `%hi/%lo`, `%dtprel_hi/lo`, `%tprel_hi/lo`. Integration/risk/study: comments note function-name oddities; key risk is matching HI relocations with the correct LO/addend partner.
