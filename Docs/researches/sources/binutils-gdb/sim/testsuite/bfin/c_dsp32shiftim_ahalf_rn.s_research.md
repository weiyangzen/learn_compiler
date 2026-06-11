# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rn.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rn.s`
- Purpose: arithmetic right shifts on negative halfword data and negative high-half sources.
- Key items: `>>>` is used throughout on `.L` and `.H`; some blocks inject literal negatives like `R2.L = -15` and `R3.L = -16`.
- Integration/risk/study: verifies sign extension on 16-bit arithmetic right shifts; some blocks reuse prior register state or reload the same reg twice, so expected values matter more than the comments.
