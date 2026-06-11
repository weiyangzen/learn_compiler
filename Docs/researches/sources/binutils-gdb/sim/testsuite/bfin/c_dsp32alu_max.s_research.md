# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_max.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_max.s`
Purpose: tests whole-register `MAX` over many signed value combinations and chaining patterns. Symbols/config: `Rn = MAX ( Ra , Rb )` only, with later blocks reusing computed values in new comparisons. Dependencies/integration: signed max datapath regression for DSP32 ALU DREG ops. Risks/study notes: no `(V)` modifier here, so use it as the baseline before the packed-lane variant.
