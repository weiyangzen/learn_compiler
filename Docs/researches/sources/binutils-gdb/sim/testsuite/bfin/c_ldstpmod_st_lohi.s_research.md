# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_lohi.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_lohi.s`
Covers mixed halfword stores and loads using both `.L` and `.H` register halves. Unlike the dedicated hi/lo files, this one intentionally interleaves low-half and high-half stores, then reconstructs full registers from memory to validate byte/halfword placement. Integration-wise it is good coverage for partial-register store encoding and merge-on-load behavior; the key study note is that many expected registers combine freshly loaded halves with older untouched halves.
