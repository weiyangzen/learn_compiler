# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_xb.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_xb.s`
Purpose: fixed-address signed-byte loads `B [P] (X)` without auto-update. Dependencies are static data tables and `CHECKREG`; integration role is the simplest `xb` load-path semantic check, and the main study note is that only the sign extension changes versus the `(Z)` sibling.
