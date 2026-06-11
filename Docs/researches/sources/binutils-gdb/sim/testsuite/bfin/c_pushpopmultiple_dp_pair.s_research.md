# Research: sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dp_pair.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dp_pair.s`
Purpose: similar to the previous file, but exercises paired mixed-group forms like `[ -- SP ] = ( R7:0, P5:1 )` and `( R7:0, P5:1 ) = [ SP ++ ]`. Important configuration is the interleaved initialization of `R*` and `P*` sets and the paired restore checks; it depends on `testutils.inc` and integrates as encoder/decoder coverage for the pair form rather than separate pushes. Risk/study note: paired forms test not just values but packing order on the stack, so failures here can indicate ABI-visible save/restore bugs.
