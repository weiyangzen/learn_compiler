# Research: sources/binutils-gdb/sim/testsuite/bfin/issue112.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue112.s`
This file targets a parallel multiply/accumulator writeback corner case. It seeds `A0` and `A1`, then executes `A1 += R0.L * R1.L (M), R0.L = ( A0 = R0.H * R1.H ) (IH)` and checks the visible `A1.w`/`A1.x` pieces afterward. Integration role: issue-slot ordering and accumulator result formatting.
