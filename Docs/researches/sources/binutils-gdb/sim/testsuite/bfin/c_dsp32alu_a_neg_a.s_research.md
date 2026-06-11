# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a_neg_a.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a_neg_a.s`
Purpose: accumulator unary negation counterpart to the abs test, checking repeated `-A` application and cross-accumulator copies. Symbols/config: `A0 = - A0`, `A1 = - A0`, then `R1/R2 = A?.w`. Dependencies/integration: confirms unary negate on accumulators and sign inversion round-tripping. Risks/study notes: useful to compare directly against the abs file because both rely on the same initial negative seed.
