# Research: sources/binutils-gdb/sim/testsuite/bfin/hwloop-branch-in.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-branch-in.s`
This file tests entering a hardware loop at different points via `RTS` and `JUMP (P1)`. The labels `hws`, `hwm`, `hwe`, and `hwp` represent start/middle/end/post regions; the macro families prepare `LT0`/`LB0`, seed `LC0`, and then check `R5`/`R6`/`R7` increments and the resulting `LC0`. Integration role: corner-case semantics when control flow jumps into an already-declared loop body.
