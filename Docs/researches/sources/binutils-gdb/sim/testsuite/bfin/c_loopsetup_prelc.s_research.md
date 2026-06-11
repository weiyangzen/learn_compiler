# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_prelc.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_prelc.s`
Single-level loop test with preloaded `LC0`/`LC1`, then later direct `LCx = Preg` assignments. It acts as a bridge between simple loop-count tests and the nested preloaded-counter cases. Study note: because `LC0`/`LC1` are live architectural state, later loops intentionally reuse values left by prior code.
