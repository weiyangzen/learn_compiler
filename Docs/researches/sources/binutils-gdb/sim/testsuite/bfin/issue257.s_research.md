# Research: sources/binutils-gdb/sim/testsuite/bfin/issue257.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue257.s`
Purpose: regression for `RND20` subtraction into a register half. `R2.H = R0 - R1 (RND20)` is expected to produce zero, and the file then checks `AZ == 1` and `AN == 0`. It is a small arithmetic-rounding flag test.
