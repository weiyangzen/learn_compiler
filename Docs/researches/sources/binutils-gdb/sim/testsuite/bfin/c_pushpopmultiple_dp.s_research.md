# Research: sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dp.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dp.s`
Purpose: tests stack save/restore of mixed data-register and pointer-register groups, but issued as separate multiple-push and multiple-pop operations. Key instructions are `[ -- SP ] = ( R7:n )`, `[ -- SP ] = ( P5:n )`, and matching `( R7:n ) = [ SP ++ ]` / `( P5:n ) = [ SP ++ ]`; it depends on `testutils.inc` and uses `FP = SP` to stabilize the frame. Integration role is core stack-frame semantics for grouped register lists; study note: it checks restore order strictly, so it is useful for confirming stack layout and register ordering conventions.
