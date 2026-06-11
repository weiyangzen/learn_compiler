# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-data.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-data.s`
Purpose: DT_RELR tests for symbol references in `.data` with different visibility and alignment. Important symbols/config: local/hidden/global/absolute/weak/_DYNAMIC symbols, aligned vs unaligned data sections. Integration/risk/study: comment notes unaligned sections are not packed; this file maps which reference kinds should become RELR candidates.
