# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_h.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_h.s`
Purpose: fixed-address halfword stores `W [P] = Rn`, verified by full-word rereads. Integration role is 16-bit masking/endian coverage for stores; risk is slightly denser sequencing because one region is overwritten twice before readback.
