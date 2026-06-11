# Research: sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap-3.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap-3.s`
Delay-slot swap legality test for `jal` and `jr` with `addiu` using small immediates, symbolic values, and boundary constants. `.set foo`/`.set bar` give absolute constants to see whether GAS treats the delay-slot instruction as safe to move.
