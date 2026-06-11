# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_af.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_af.s`
- Purpose: checks full-register arithmetic shift immediate behavior without saturation.
- Key items: left shifts `Rn = Rn << imm` and arithmetic right shifts `R? = R? >>> imm` across large counts up to `31`.
- Integration/risk/study: this is the baseline arithmetic-shift test for 32-bit regs; no ASTAT saturation or overflow state is examined.
