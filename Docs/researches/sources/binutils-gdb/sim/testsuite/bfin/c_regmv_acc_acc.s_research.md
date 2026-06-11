# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_acc_acc.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_acc_acc.s`
Purpose: tests accumulator-to-accumulator moves and subfield transfers between `A0` and `A1`, especially `.w` and `.x`. Important symbols are `A0`, `A1`, `A?.w`, `A?.x`, and the checks showing sign-extension behavior (`0xFFFFFFFF`) when `.x` is read; it depends on `testutils.inc` and integrates as accumulator move semantics coverage. Study note: the file is useful for understanding that `.w` preserves the 32-bit low part while `.x` exposes the extension/sign state, not an arbitrary upper 32-bit payload.
