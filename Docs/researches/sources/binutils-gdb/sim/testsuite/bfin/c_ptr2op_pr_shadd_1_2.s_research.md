# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_shadd_1_2.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_shadd_1_2.s`
Purpose: validates Blackfin pointer-register shifted-add forms across `P1..P5`, `SP`, and `FP`, using patterns like `Px = ( Px + Py ) << 1/2`. Important symbols are `imm32`, `CHECKREG`, and the explicit expected post-shift values; the file depends on `testutils.inc` for harness macros and integrates as pure ALU/ptr2op coverage for the simulator. Risk/study note: results are very encoding/width sensitive because the same source register is reused immediately, so this is a good file for checking operand read-before-write behavior on pointer regs.
