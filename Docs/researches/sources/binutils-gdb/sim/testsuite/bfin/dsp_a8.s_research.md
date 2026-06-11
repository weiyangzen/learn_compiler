# Research: sources/binutils-gdb/sim/testsuite/bfin/dsp_a8.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_a8.s`
This is the dual-result packed add/sub regression where two operations issue together, e.g. `R6 = R0 + R1, R7 = R0 - R1`. It tests non-saturating overflow and saturating positive behavior, checking both destination ordering and the shared flag result. Integration role: combined-lane execution semantics rather than single-result arithmetic.
