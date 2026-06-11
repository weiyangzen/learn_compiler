# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-6.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-6.s`
Pure boundary-expression test for r6 PC-relative branch/load instructions using `(. + 4) +/- limit` style formulas and an `offset` parameter. It directly targets maximum/minimum encodable distances for `b`, `bc`, `beqzc`, `lwpc`, and `ldpc`.
