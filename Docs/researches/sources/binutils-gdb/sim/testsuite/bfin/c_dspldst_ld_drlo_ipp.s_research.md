# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drlo_ipp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drlo_ipp.s`
- Purpose: low-halfword loads with post-increment and post-decrement addressing.
- Key items: expected values show the halfword stream stepping through adjacent 16-bit slices of the 32-bit `.dd` data.
- Integration/risk/study: another address-generator plus endianness regression; useful when debugging halfword stride bugs.
