# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bitclr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bitclr.s`
Straightforward test of `BITCLR` across all 32 bit positions, starting from `0xffffffff`. It accumulates state across four 8-bit groups, so each later `CHECKREG` verifies both the newly cleared bit and persistence of earlier clears. This integrates as single-instruction ALU coverage; study it as a cumulative mask evolution.
