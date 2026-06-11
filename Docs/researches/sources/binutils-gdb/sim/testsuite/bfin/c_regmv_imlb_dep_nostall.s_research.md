# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dep_nostall.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dep_nostall.s`
Purpose: exercises immediate-consumption move chains among `P*`, `I*`, `M*`, `L*`, and `B*` that should forward without a stall. Important symbols are the many cross-class moves (`I0 = P0`, `B0 = M0`, `P1 = M1`, etc.) and end-of-block readback via `R*`; it depends on `testutils.inc` and integrates as no-stall hazard coverage for non-data register files. Risk/study note: several blocks intentionally reuse transformed state from earlier assignments, so the interesting property is not raw move correctness alone but whether chained forwarding preserves the latest value.
