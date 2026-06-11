# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_pr.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_pr.s`
Purpose: validates data-register to pointer-register moves for `P1`, `P2`, `P4`, `P5`, and `FP`. It depends on `testutils.inc`, uses repeated `imm32` patterns with identical fanout per source register, and integrates as DR-to-PR move coverage. Study note: `P3` and `SP` are not exercised as destinations here, so this file is a subset test rather than total PR coverage.
