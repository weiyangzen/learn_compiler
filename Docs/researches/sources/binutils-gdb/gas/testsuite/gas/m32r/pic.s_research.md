# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/pic.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/pic.s`
Purpose: PIC relocation coverage for M32R. Important symbols/config: GOTPC24, GOTPC HI/LO, GOT24, GOT16, PLT sequences using `bl.s`, `ld24`, `seth`, `add3`, `or3`, and symbols `_GLOBAL_OFFSET_TABLE_`, `sym`, `sym2`, `func`. Dependencies/integration: checks relocation syntax and emitted types for position-independent code. Risks/study notes: comments map each sequence to specific relocation families.
