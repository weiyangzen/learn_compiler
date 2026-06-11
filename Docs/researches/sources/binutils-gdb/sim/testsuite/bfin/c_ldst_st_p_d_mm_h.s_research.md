# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm_h.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm_h.s`
Purpose: post-decrement halfword stores, then readback as words. Integration role is decrement-by-2 and halfword-lane placement coverage; risk is high debug complexity because later expected words combine newly written halves with untouched neighboring halves.
