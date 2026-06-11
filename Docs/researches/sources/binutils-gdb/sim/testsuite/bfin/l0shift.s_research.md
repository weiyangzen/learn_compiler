# Research: sources/binutils-gdb/sim/testsuite/bfin/l0shift.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/l0shift.s`
This is a trivial regression: shifting a register right by zero must leave it unchanged. `r5 = r2 >> 0` should preserve both halves of `r2`. It likely exists because a previous optimizer/decoder path mishandled zero counts.
