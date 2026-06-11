# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_b.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_b.s`
Purpose: fixed-address byte stores `B [P] = Rn`, verified by reading back full words so only the low byte should change. Role is byte-lane masking and endianness coverage; study note is that upper 24 bits intentionally remain from the preloaded `.dd` contents.
