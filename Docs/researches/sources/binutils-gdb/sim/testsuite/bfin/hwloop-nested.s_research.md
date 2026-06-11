# Research: sources/binutils-gdb/sim/testsuite/bfin/hwloop-nested.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-nested.s`
Purpose: regression for overlapping nested hardware loops that share an end label. The outer loop runs over labels `1f..3f`, the inner loop over `2f..3f`, and the test checks mid-execution that `R0`, `R1`, `LC0`, and `LC1` match the expected nesting state when `R1 == 2`. It covers a subtle loop-control bookkeeping case.
