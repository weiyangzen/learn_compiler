# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_rn.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_rn.s`
- Purpose: logical right shifts on negative halfword patterns, emphasizing zero-fill rather than arithmetic sign extension.
- Key items: uses `>>` on `.L` and `.H`, with explicit negative literals and mixed full-register preservation.
- Integration/risk/study: a good pair with `c_dsp32shiftim_ahalf_rn.s`; the expected values show the semantic gap between logical and arithmetic right shift.
