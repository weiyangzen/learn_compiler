# Research: sources/binutils-gdb/sim/testsuite/bfin/issue89.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue89.s`
This file tests accumulator rotate by a variable count. `A0` is built from `R7`, rotated by `R2.L`, and the expected `A0.w`/`A0.x` pieces are checked through `R4`/`R5`. Integration role: special accumulator rotate semantics.
