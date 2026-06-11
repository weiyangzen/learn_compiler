# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dreg.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dreg.s`
Full 32-bit store/load regression for post-modify addressing with many base registers and increments. Each block writes seven dwords through one base register, resets pointers, then reads them back in a different register order to prove both data placement and post-increment progression. This is an integration test for the ordinary `[...] = Rn` and `Rn = [...]` addressing path; risk is heavy reliance on repeated pointer reinitialization and intentionally overlapping increment patterns.
