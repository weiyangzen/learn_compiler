# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-discard.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-discard.s`
Purpose: Ensures DT_RELR generation ignores references living in discarded sections. Important symbols/config: discarded GOT uses and discarded `.quad` references for local/hidden/global/absolute/weak/_DYNAMIC. Integration/risk/study: linker must avoid emitting live RELR state from dead input sections.
