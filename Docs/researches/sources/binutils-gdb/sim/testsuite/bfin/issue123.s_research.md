# Research: sources/binutils-gdb/sim/testsuite/bfin/issue123.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue123.s`
This is a small parallel-halfword multiply regression. `R6.H = R4.H * R0.L (M), R6.L = R4.L * R0.H (ISS2)` must produce `0x8000` in both halves. Integration role: result-lane placement and rounding/mode interaction.
