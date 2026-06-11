# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/no_thin_add_sub_8_16.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/no_thin_add_sub_8_16.s`
Purpose: ensures 8/16-bit symbol differences are handled distinctly from 32/64-bit thinning rules. Important symbols/config: `.byte`, `.2byte`, `.4byte`, `.8byte` of `global_a - .`. Dependencies/integration: exercises relocation exportability and width-specific handling. Risks/study notes: very compact but important for BFD relocation class selection.
