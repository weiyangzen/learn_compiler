# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-3a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-3a.s`
Purpose: Adds thousands of extra `%got` references to `foo` while also testing page sharing for `foo`/`bar`. Important symbols/config: macro `makeref`, function `f1`, `.rept 8000`. Integration/risk/study: stresses GOT size/overflow and page-entry reuse under heavy reference counts.
