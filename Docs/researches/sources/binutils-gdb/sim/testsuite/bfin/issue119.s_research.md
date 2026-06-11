# Research: sources/binutils-gdb/sim/testsuite/bfin/issue119.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue119.s`
This file targets destination ordering for mixed multiply forms. One line writes `R2.H = ... (M), R2.L = ... (TFU)`, another writes full-register destinations `R3 = ... (M), R2 = ... (FU)`, and the checks verify both halves/results land correctly. Integration role: multi-result multiply encoding semantics.
