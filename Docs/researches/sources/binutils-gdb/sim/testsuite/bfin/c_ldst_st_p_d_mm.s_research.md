# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm.s`
Purpose: word stores with both post-increment and post-decrement across many pointer registers, followed by full readback passes. It integrates as the primary store/update regression for the sim; main risk is complex pointer choreography, so a failure could be data-placement, update-step, or reset logic.
