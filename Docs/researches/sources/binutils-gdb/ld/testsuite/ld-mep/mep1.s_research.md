# Research: sources/binutils-gdb/ld/testsuite/ld-mep/mep1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mep/mep1.s`
Purpose: MeP weak-symbol call/jump relocation test with low/high memory sections. Important symbols/config: weak `bar`, `.text1`, `.text2`, both `bsr bar` and `jmp bar`. Integration/risk/study: comments note special handling only for high-memory `bsr`.
