# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drhi_ipp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drhi_ipp.s`
- Purpose: same high-halfword load, but with post-increment and post-decrement.
- Key items: `W [ I? ++ ]` advances by halfword, so expected results alternate through low/high 16-bit pieces of the `.dd` data stream.
- Integration/risk/study: good for validating byte-step `+2` behavior and little-endian word splitting.
