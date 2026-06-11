# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_ipp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_ipp.s`
- Purpose: full-word stores with post-increment and post-decrement.
- Key items: writes sequentially into zeroed buffer regions, reloads from reset base pointers to confirm forward writes, then writes backward from offset base addresses and reloads again.
- Integration/risk/study: strong store+AGU integration test; the file intentionally reserves blank `.data` space for destructive writes.
