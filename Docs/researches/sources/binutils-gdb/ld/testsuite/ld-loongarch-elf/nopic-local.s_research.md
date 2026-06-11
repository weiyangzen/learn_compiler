# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-local.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-local.s`
Purpose: Same value-check program, but `g_nopic` is defined locally in `.data`. Important symbols/config: local object `g_nopic`, `main`, `%pc_hi20/%pc_lo12` direct PC-relative addressing instead of GOT. Integration/risk/study: contrasts linker behavior for local non-PIC data references; the DWARF entry also records a concrete location for `g_nopic`.
