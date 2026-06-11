# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p.s`
Purpose: fixed-address 32-bit word loads from memory into D regs using `[P]` with no auto-update. Dependencies are `testutils.inc`, `loadsym`, and local `.data` tables; integration role is core load-path/endian sanity for the simulator, and the risk is that it only covers aligned word reads.
