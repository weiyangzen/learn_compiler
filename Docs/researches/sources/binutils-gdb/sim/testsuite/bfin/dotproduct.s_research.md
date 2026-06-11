# Research: sources/binutils-gdb/sim/testsuite/bfin/dotproduct.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dotproduct.s`
Purpose: compute a 128-sample dot product from two 1.15 input buffers using separate accumulators for low and high halves. The core loop loads `R0`/`R1`, accumulates `A1 += R0.H * R1.H` and `A0 += R0.L * R1.L`, then folds the totals with `R0 = ( A0 += A1 )` and compares against `0x00545600`. It integrates as a straightforward DSP MAC example and correctness test.
