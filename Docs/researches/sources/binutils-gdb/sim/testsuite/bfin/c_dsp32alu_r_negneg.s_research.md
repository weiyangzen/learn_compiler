# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_r_negneg.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_r_negneg.s`
Purpose: DREG unary negation with `(V)` coverage, including repeated sign flips and transitive application through different destination registers. Symbols/config: every instruction is `Rn = - Rm (V)`. Dependencies/integration: packed/variant negate regression for DSP32 ALU DREG operations. Risks/study notes: because negation is repeatedly chained, this file can expose lane saturation or sign-handling bugs quickly.
