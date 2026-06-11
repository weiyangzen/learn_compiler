# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_pp_b.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_pp_b.s`
Purpose: post-increment byte stores, followed by word reads that show the accumulated byte stream in little-endian order. Integration role is forward byte-store lane/update coverage; study note is that only a small front slice of each destination area is reread, so the test is strong on sequencing but not exhaustive on all modified bytes.
