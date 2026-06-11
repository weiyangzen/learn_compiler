# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drlo_ipp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drlo_ipp.s`
- Purpose: low-halfword stores with post-increment and post-decrement.
- Key items: sequential halfword stores create packed 32-bit readback patterns like `0x23453456`, then reverse-direction stores are validated from offset bases.
- Integration/risk/study: strong endianness and pointer-update test for partial stores; blank buffer space is used as the write target.
