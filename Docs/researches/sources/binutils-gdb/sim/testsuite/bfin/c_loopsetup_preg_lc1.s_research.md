# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_lc1.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_lc1.s`
Direct-`LC1` counterpart to the previous file. It proves the second loop counter behaves the same as `LC0` for straightforward single-loop usage. The only real risk is assuming both counters share identical initialization paths in the simulator without separate verification; this file provides that verification.
