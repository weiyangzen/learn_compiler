# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-4b.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-4b.s`
Purpose: References 16 mergeable constants in a way that should need at most two page entries after merge. Important symbols/config: repeated `%got_page(1f)`/`%got_ofst(1f)` around inline `.rodata.cst4` constants, large `.bss` symbol `g`. Integration/risk/study: validates page-entry coalescing across merged constant instances.
