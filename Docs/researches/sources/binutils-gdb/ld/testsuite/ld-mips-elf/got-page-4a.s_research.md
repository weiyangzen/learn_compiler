# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-4a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-4a.s`
Purpose: Creates mergeable constant data laid out so each requested value sits on a separate page pre-merge. Important symbols/config: `.rodata.cst4`, evolving `x`/`y` constants, huge repeated filler. Integration/risk/study: provider side for page-entry reduction after merging.
