# Research: sources/binutils-gdb/sim/testsuite/bfin/issue205.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue205.s`
This file targets `EXPADJ` in parallel with a memory store. `R0.L = EXPADJ( R2 , R1.L ) || [ P2 ] = R0` must both compute the adjusted exponent in `R0` and store the precomputed word intact so a reload into `R6` sees `0xffff0017`. Integration role: data hazard/order correctness between ALU result generation and memory side effects.
