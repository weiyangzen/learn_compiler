# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dr.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dr.s`
Purpose: exhaustive moves from `I*`, `M*`, `L*`, and `B*` into data registers, again using source fanout patterns. Important symbols are the grouped source initializations and repeated `Rn = Ix/Mx/Lx/Bx`; it depends on `testutils.inc` and integrates as the reverse-direction companion to `c_regmv_dr_imlb.s`. Study note: because every source is broadcast to many destinations, it is a good reference for checking that these register classes are all readable as plain 32-bit values.
