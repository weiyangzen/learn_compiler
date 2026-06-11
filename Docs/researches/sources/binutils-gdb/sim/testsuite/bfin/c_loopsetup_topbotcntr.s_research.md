# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_topbotcntr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_topbotcntr.s`
Tests direct programming of loop top (`LT0/LT1`), bottom (`LB0/LB1`), and counter (`LC0/LC1`) registers instead of using `LSETUP`. The third block runs two hardware loops concurrently by explicitly setting both loop-controller register triplets. Integration role is validating the low-level loop register interface the simulator exposes.
