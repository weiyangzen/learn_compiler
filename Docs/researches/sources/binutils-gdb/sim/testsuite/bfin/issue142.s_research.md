# Research: sources/binutils-gdb/sim/testsuite/bfin/issue142.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue142.s`
This file is another `SAA` regression with full-width accumulator inputs and `I0`/`I1` seeded to small values. After `SAA ( R3:2 , R3:2 ) (R)`, it checks precise `A0.w` and `A1.w` results while requiring both `A0.x` and `A1.x` to remain zero. Integration role: exact arithmetic behavior for this special accumulator instruction.
