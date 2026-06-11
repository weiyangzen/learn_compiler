# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p_mm.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p_mm.s`
Purpose: pointer-register loads with post-decrement from multiple regions, including `SP` and `P3` preservation through I regs. Integration role is decrementing pointer-load coverage, and the main risk is compounded statefulness because both source pointers and destination pointers are special registers.
