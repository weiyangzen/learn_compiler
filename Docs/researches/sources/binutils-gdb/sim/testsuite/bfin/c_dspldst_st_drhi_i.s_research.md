# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drhi_i.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drhi_i.s`
- Purpose: stores `R?.H` as 16-bit memory writes at fixed addresses, then reloads full words.
- Key items: `W [Ix] = R?.H`; expected 32-bit memory words combine the new high-halfword with the original untouched neighboring halfword from `.data`.
- Integration/risk/study: important merge test for partial-word stores and endianness; only aligned halfword writes are covered.
