# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhh.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhh.s`
- Purpose: vector halfword logical shifts with `(V)` encoding.
- Key items: left shifts operate lane-wise; right shifts use logical `>> (V)`, so high bits are zero-filled per 16-bit lane.
- Integration/risk/study: contrast file to `c_dsp32shiftim_ahh.s`; especially useful for checking that vector right shift does not sign-extend.
