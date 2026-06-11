# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_imlb.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_imlb.s`
Purpose: tests moving every data register into all `I*`/`M*` registers and then, later, into all `L*`/`B*` registers, with readback through `R*`. Important symbols are `I0..I3`, `M0..M3`, `L0..L3`, `B0..B3`; it depends on `testutils.inc` and integrates as DR-to-address-generator/register-file coverage. Study note: this is a width-preservation test as much as a move test because all expected values remain full 32-bit patterns.
