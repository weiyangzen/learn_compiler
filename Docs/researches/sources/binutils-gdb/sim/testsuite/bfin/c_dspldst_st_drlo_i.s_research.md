# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drlo_i.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drlo_i.s`
- Purpose: stores `R?.L` to fixed memory addresses as halfwords, then reloads full words.
- Key items: `W [Ix] = R?.L` overwrites the low halfword of each 32-bit memory word while preserving the other half.
- Integration/risk/study: useful counterpart to `st_drhi_i`; expected full-word results make halfword merge semantics explicit.
