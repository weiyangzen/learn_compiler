# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_div2_lc0.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_div2_lc0.s`
Tests `LSETUP` with `LC0` loaded from `Preg >> 1`, so the loop count comes from a shifted pointer register value. Three sequential loop blocks verify the transformed counts on arithmetic updates. Integration role is the `preg/2` loop-count encoding path for `LC0`; study note is that expected counts come from the half-value, not the original `P` register.
