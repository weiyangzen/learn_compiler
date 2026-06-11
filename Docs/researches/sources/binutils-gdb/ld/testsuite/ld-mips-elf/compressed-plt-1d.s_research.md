# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1d.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1d.s`
Purpose: Generates `%got(symbol)` references for every matrix symbol. Important symbols/config: `.option pic2`, `lw $2,%got(\name)($gp)`. Integration/risk/study: forces GOT entries for the same symbol matrix.
