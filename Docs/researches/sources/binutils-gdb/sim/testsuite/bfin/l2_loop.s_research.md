# Research: sources/binutils-gdb/sim/testsuite/bfin/l2_loop.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/l2_loop.s`
Purpose: validate `LSETUP` loop boundary behavior when both loop-start and loop-end instructions write memory with post-increment. The loop stores `r0` to `[i0++]` twice per trip for 10 iterations, and the final pointer delta of `0x50` proves both writes executed the expected number of times. Integration role: hardware loop accounting.
