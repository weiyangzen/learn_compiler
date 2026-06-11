# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-first2.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-first2.s`
Purpose: counterpart test where function starts with prologue/code before literal-requiring instruction. Important symbols: `f`, `addi a1,a1,-16`, `movi a2, 0x20170331`. Dependencies/integration: checks auto literal generation when first frag is ordinary code. Risks/study: useful for first-fragment alignment/pool heuristics.
