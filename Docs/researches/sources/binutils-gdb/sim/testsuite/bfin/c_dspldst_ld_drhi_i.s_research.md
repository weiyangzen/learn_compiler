# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drhi_i.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drhi_i.s`
- Purpose: loads 16-bit memory values into `R?.H` from fixed addresses.
- Key items: `R?.H = W [Ix]` with zero-initialized regs makes placement obvious; expected words take the upper halfword from memory while the lower half stays zero.
- Integration/risk/study: useful endianness/packing test for halfword-to-high-half loads; no pointer movement is involved.
