# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_lohi.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_lohi.s`
Validates writing post-modify halfword loads directly into register halves via `Rn.L = W[...]` and `Rn.H = W[...]`. The important symbols are the staged pointer resets plus reused registers, because expected values depend on preserving the untouched half of each `R` register across later halfword writes. This integrates as a fine-grained test of partial-register write behavior in the simulator; the main study point is to separate addressing correctness from hi/lo merge correctness.
