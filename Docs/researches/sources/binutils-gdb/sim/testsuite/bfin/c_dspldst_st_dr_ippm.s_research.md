# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_ippm.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_ippm.s`
- Purpose: full-word stores using explicit modify regs `M0..M3`.
- Key items: `[ I? ++ M? ] = R?` followed by symmetric readback with the same modifiers; here all modifiers are `4`.
- Integration/risk/study: validates post-modify store addressing and loadback consistency; modifier variety is limited.
