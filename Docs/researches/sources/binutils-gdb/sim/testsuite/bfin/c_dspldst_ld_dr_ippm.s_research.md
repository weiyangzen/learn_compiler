# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_ippm.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_ippm.s`
- Purpose: word loads with explicit modify regs via `[ I? ++ M? ]`.
- Key items: `M0..M3` are set to `0` or `4`, then changed mid-test; readback proves that the load and modify happen in the right order.
- Integration/risk/study: stronger AGU coverage than plain `++`; it does not test circular buffers or negative modifiers.
