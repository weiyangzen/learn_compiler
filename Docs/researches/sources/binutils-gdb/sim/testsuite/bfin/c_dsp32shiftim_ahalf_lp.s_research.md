# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_lp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_lp.s`
- Purpose: arithmetic left shifts on positive halfword data, again across `RLx`, `RHx`, and mixed source/destination pairings.
- Key items: staged scenarios verify immediate counts from `0` to `15`, both low-half and high-half writeback, and cross-register dependency chains.
- Integration/risk/study: complements the negative-input file by making truncation/bit growth easier to reason about; overflow is observed only through final values.
