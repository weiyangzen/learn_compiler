# Research: sources/binutils-gdb/sim/testsuite/bfin/issue129.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue129.s`
Purpose: regression for `BREV` arithmetic on pointer registers. Two cases add a bit-reversed `P0` into `P4` and then compare the resulting high/low halves after copying `P4` back to `R0`. It covers a relatively obscure address-generation mode.
