# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_ipp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_ipp.s`
- Purpose: word loads with post-increment and post-decrement addressing.
- Key items: `R? = [ I? ++ ]` first walks forward through large tables, then `R? = [ I? -- ]` walks backward from the advanced positions.
- Integration/risk/study: validates address-generator update logic and data sequencing; depends on sufficiently long data tables and aligned words.
