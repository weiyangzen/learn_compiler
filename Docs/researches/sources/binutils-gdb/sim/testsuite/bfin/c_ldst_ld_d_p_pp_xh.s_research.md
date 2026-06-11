# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp_xh.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp_xh.s`
Purpose: post-increment signed-halfword loads `W [P++] (X)`. It integrates as the forward counterpart to `mm_xh`; main risk is narrow lane coverage, though the chosen `0x8xxx` halfwords are sufficient to expose sign bugs.
