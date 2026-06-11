# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-6.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-6.s`
Purpose: Opposite mergeable case where far-apart source instances collapse to one value and should use one page entry. Important symbols/config: repeated local label `1:` inside `.rodata.cst4` blocks, `%got_page(1f)`. Integration/risk/study: checks that original source spacing does not leak into final page accounting.
