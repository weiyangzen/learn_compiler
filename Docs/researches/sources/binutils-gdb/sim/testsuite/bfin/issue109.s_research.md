# Research: sources/binutils-gdb/sim/testsuite/bfin/issue109.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue109.s`
Purpose: regression for 16-bit arithmetic shift with the boundary magnitude `-32`. `R1.L = 0x8000`, `R0.L = -32`, and `ASHIFT R1.L BY R0.L` must sign-fill to `0xffff`. This is a very narrow shift-decoder edge-case test.
