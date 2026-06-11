# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_b.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_b.s`
Purpose: fixed-address byte loads `B [P] (Z)` with zero extension. It uses `BFIN_HOST` guards to hardcode one expected path when host execution cannot model the same addressing, and integrates as byte-lane selection coverage; main risk is that the guarded fallback can hide real memory-loader issues on host builds.
