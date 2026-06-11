# Research: sources/binutils-gdb/gas/testsuite/gas/mips/hilo-diff.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/hilo-diff.s`
Stress test for `%hi/%lo` on differences of local symbols, both forward and backward, across carry boundaries near `0x8000` and larger distances. It is a strong study file for how GAS computes hi/lo pairs on relocatable local differences without external symbols.
