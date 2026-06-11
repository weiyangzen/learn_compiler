# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drhi_ipp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drhi_ipp.s`
- Purpose: high-halfword stores with post-inc/post-dec addressing.
- Key items: successive `W [ I? ++ ] = R?.H` writes pack into adjacent halfwords, and later readback via full-word loads verifies pairing.
- Integration/risk/study: this is dense evidence for halfword address stepping and overwrite ordering; behavior is endian-sensitive by construction.
