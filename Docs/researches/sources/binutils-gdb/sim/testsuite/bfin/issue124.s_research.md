# Research: sources/binutils-gdb/sim/testsuite/bfin/issue124.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue124.s`
Purpose: accumulator addition with only the `X` halves populated. `A0` and `A1` are both set to `x = 0x80`, `w = -1`, then `R5 = ( A0 += A1 )` is executed and the test checks `A0.w == 0` and `A0.x == 0xff80`. This targets accumulator carry/extension behavior rather than general arithmetic.
