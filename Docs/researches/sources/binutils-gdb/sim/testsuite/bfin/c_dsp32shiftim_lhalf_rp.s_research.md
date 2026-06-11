# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_rp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_rp.s`
- Purpose: logical right shifts on positive halfword data, including high-half-to-low-half transfers.
- Key items: immediate counts range from `0/1` through `15`, with a few `LSHIFT` explicit forms.
- Integration/risk/study: mostly verifies decode and zero-fill behavior; several blocks also validate that unaffected halves stay preserved.
