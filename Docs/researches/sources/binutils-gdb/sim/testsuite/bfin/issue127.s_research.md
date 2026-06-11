# Research: sources/binutils-gdb/sim/testsuite/bfin/issue127.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue127.s`
This file targets `SAA ( R1:0 , R3:2 ) (R)` behavior. After seeding both accumulators and general registers, it executes `SAA` and verifies that `A0.x` and `A1.x` are both zero. Integration role: special-accumulator op semantics and accumulator high-part cleanup.
