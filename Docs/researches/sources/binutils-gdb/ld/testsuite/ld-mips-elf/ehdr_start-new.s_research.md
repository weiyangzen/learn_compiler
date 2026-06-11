# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/ehdr_start-new.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/ehdr_start-new.s`
Purpose: Tests weak `__ehdr_start` reference in newer PIC ABI setup style. Important symbols/config: `.abicalls`, `.cplocal`, `.cpsetup`, `lw $2, __ehdr_start`. Integration/risk/study: verifies linker synthesis/availability of `__ehdr_start` under new ABI code sequences.
