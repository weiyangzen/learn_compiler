# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dr_hi.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dr_hi.s`
Tests storing the high halfword of data registers with `W [ Pn ] = Rm.H`, then reading back into high halves to verify memory contents. `imm32` seeds recognizable hi/lo patterns, `loadsym` places pointers at staggered offsets, and `CHECKREG` confirms only the stored halfword changed. Its integration role is store-side coverage for halfword extraction and memory write routing; risk is that the readback also writes only `.H`, so low halves remain prior state and must be mentally tracked.
