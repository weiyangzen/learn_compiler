# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_aa_negneg.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_aa_negneg.s`
Purpose: dual-accumulator negation test for `A1 = -A1, A0 = -A0`, including double application to recover the original values. Symbols/config: parallel accumulator updates followed by `A?.w` checks. Dependencies/integration: pair-lane version of the unary negate regression. Risks/study notes: a good file for confirming that the two accumulator lanes are independent yet correctly issued together.
