# Research: sources/binutils-gdb/sim/testsuite/bfin/div0.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/div0.s`
Purpose: simple signed divide smoke tests using `DIVS` followed by 16 `DIVQ` iterations. It covers 70/5, 3272/55, and 32767/55 and checks the low-half quotient results 14, 59, and 595. Integration-wise it validates the standard division loop pattern.
