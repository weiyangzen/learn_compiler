# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_raise_mv_ppop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_raise_mv_ppop.S`
Purpose: same operating-mode interrupt harness, but now AC-stage `RAISE` is combined with both register moves and grouped push/popmultiple. Important symbols are the staged saves `[ -- SP ] = ( R7:n )`, restores `( R7:n ) = [ SP ++ ]`, and handlers that increment `I*`; it integrates as mixed control-flow and stack-semantics coverage. Study note: final `I0..I3` checks show which interrupts were actually taken, so this file is useful for separating handler side effects from register restore effects.
