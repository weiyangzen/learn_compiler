# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_aa_absabs.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_aa_absabs.s`
Purpose: dual-accumulator instruction coverage for `A1 = ABS A1, A0 = ABS A0`. Symbols/config: both accumulators are loaded first, then transformed in parallel and read back twice. Dependencies/integration: exercises paired DSP32 ALU issue semantics rather than single-accumulator forms. Risks/study notes: because both lanes are updated together, this can catch lane-crossing or scheduling bugs absent in unary tests.
