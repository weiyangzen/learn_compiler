# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_vmaxvmax.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_vmaxvmax.s`
- Purpose: covers two-input `VIT_MAX(Ra, Rb)` returning full registers, in both `(ASL)` and `(ASR)` modes.
- Key items: chained full-register updates like `R1 = VIT_MAX(R1, R0) (ASL)` and later ASR chains validate lane-wise propagation through multiple dependencies.
- Integration/risk/study: stronger integration test than `c_dsp32shift_vmax.s` because it stresses read-after-write chains and two-source decode; still no flag or accumulator verification.
