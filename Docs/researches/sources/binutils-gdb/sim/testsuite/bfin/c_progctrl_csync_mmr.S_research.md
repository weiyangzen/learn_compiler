# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_csync_mmr.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_csync_mmr.S`
Focused ordering test that writes timer MMRs and immediately reads them back, relying on `CSYNC` to make the writes visible. It is essentially the same register sequence as `c_mmr_timer.S`, but here the barrier is the feature under test. This integrates as memory-mapped control-flow synchronization coverage.
