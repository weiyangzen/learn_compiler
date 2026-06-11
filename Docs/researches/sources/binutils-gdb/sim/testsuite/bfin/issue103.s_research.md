# Research: sources/binutils-gdb/sim/testsuite/bfin/issue103.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue103.s`
This is a targeted regression for a parallel issue form that reads `A1` while writing `A0`: `R5 = A1 , A0 = R1.L * R0.L (FU)`. The expected `R5 == 0xffffffff` proves the old `A1` value is transferred correctly and not corrupted by the concurrent multiply. Integration role: hazard/order correctness.
