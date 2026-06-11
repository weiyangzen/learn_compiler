# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_vmax.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_vmax.s`
- Purpose: verifies single-operand `VIT_MAX` in both `(ASL)` and `(ASR)` forms, mostly by writing the computed value into `.L`.
- Key items: `A0 = R2` is seeded once, then `R?.L = VIT_MAX(R?) (ASL/ASR)` is checked across multiple patterns.
- Integration/risk/study: targets SIMD/Viterbi-style max selection and shift mode decode; it does not check flags or any accumulator side effects beyond final GPR values.
