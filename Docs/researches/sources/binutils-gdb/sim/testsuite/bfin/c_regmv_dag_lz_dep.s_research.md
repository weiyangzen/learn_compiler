# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dag_lz_dep.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dag_lz_dep.s`
Purpose: checks zero-extending immediate writes `(Z)` into DAG-related registers `I*`, `B*`, `M*`, `L*`, and selected `P*`, with immediate readback into `R*`. Important configuration is `INIT_R_REGS 0` and sequences like `I0 = 0x1122 (Z); R0 = I0;`; it depends on `testutils.inc` and integrates as forward-dependency plus zero-extension coverage. Risk/study note: every expected value has a cleared upper half, so this is a direct check that `(Z)` kills stale high bits.
