# Research: sources/binutils-gdb/sim/testsuite/bfin/dsp_a7.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_a7.s`
Purpose: test packed halfword mixed add/sub forms like `R0 +|- R1`, `R0 -|+ R1`, and `R0 -|- R1`, especially under saturation. The cases target negative and positive saturation boundaries and verify not only packed results but also the exact condition-code view of `ASTAT`. It integrates as SIMD-style ALU coverage.
