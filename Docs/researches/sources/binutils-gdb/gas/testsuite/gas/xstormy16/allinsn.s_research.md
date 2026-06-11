# Research: sources/binutils-gdb/gas/testsuite/gas/xstormy16/allinsn.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/allinsn.s`
Purpose: very broad positive opcode/addressing coverage for xstormy16. Important symbols: many global entry labels grouped by operand class (`movlmemimm`, `movgrgrii`, `bccgrgr`, etc.); includes memory modes, register halves, immediates, branches, calls, indexed external-symbol forms, and special instructions. Dependencies/integration: master assembler acceptance corpus for xstormy16 opcode and addressing tables. Risks/study: extremely broad but largely flat; use section names as taxonomy for instruction families.
