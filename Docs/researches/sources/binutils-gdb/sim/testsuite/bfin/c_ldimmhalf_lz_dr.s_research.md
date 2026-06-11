# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lz_dr.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lz_dr.s`
Purpose: zero-extending immediate-load regression for D regs via `(Z)`. It integrates as the unsigned form complement to `(X)` tests; study note is that all upper 16 bits must be cleared, so failures distinguish decode/sign-extension bugs cleanly.
