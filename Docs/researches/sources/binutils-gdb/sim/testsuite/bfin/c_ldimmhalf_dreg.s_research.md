# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_dreg.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_dreg.s`
Purpose: ISA test for `ldimmhalf` into D registers using `(X)` sign extension. It depends only on `testutils.inc`, uses `INIT_R_REGS -1` plus `CHECKREG`, and integrates as a basic assembler/simulator semantic check for positive, negative, and boundary 16-bit immediates; the main study note is that upper 16 bits are sign-extended into the full 32-bit D register.
