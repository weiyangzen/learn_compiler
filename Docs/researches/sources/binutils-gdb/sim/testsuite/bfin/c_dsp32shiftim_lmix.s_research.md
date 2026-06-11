# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lmix.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lmix.s`
- Purpose: mixed logical-shift regression across halfword, vector, accumulator, and full-register forms.
- Key items: includes `R?.H/L << imm`, `R? << imm`, `R? >> imm`, `A0 = A0 << 3`, and signed-looking inputs to expose zero-fill behavior.
- Integration/risk/study: broad logical-shift counterpart to `c_dsp32shiftim_amix.s`; comments are not always trustworthy, but the check values clearly encode intended semantics.
