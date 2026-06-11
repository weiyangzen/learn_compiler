# Research: sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dreg.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_dreg.s`
Purpose: exhaustively checks multiple push/pop on data-register ranges `R7:0` down to `R7:7`. Important symbols are the repeated `[ -- SP ] = ( R7:n )` and `( R7:n ) = [ SP ++ ]` patterns with zeroing in between; dependencies are only `testutils.inc` macros. Integration role is basic grouped D-register preservation; study note: this is a clean baseline for stack ordering before mixed-group or sequencer-stress tests.
