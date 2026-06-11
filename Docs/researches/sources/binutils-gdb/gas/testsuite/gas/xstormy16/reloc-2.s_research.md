# Research: sources/binutils-gdb/gas/testsuite/gas/xstormy16/reloc-2.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/reloc-2.s`
Purpose: forward/global/local label relocation coverage across many operand classes. Important symbols: equate `fwd1 = 1`, global `global`, local `.L1`; tests operands in `inc`, `set1`, `bn`, `mov`, `jmpf`, conditional branches, and immediate arithmetic. Dependencies/integration: validates which operand positions accept relocatable expressions and forward refs. Risks/study: dense compatibility/reference file for expression handling on this target.
