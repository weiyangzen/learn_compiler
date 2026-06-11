# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drlo_i.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drlo_i.s`
- Purpose: loads 16-bit memory values into `R?.L` from fixed addresses.
- Key items: `R?.L = W [Ix]` reads the low halfword and leaves upper halves at their initialized zero value.
- Integration/risk/study: complements the `drhi` file by isolating low-half placement; no sign-extension behavior is checked.
