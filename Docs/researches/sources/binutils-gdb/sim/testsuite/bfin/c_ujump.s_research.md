# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ujump.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ujump.s`
This is a minimal unconditional short-jump control-flow test. The chain `LAB1 -> LAB5 -> LAB4 -> LAB3 -> LAB2 -> STOP -> END` proves the jumps land correctly, while the expected zero values in `R6`/`R7` show the instructions placed after `JUMP.S` in those spots must not commit. It depends only on `testutils.inc` and serves as a compact simulator regression for short-jump sequencing and killed fall-through instructions.
