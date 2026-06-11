# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-6.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-6.s`
Purpose: negative PC-relative overflow/divisibility suite for `addkpc`, `bdec`, `bpos`, `bnop`, `callnop`, `b/call`, `callp`, `callret`, `ret`, and `retp`. Label spacing uses `.space` to hit edge distances and misaligned `+1` targets. Integration role is range enforcement for every PC-relative encoding size; risk is exact displacement origin, scale, and inclusive boundary rules.
