# Research: sources/binutils-gdb/sim/testsuite/common/alu-tst.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/common/alu-tst.c`
Host-side executable test driver for simulator ALU primitives: sets simulator word-size config macros, defines `alu_op`/`alu_test`, includes `alu-n-tst.h` four times for 8/16/32/64-bit variants, and runs all generated test tables. It integrates directly with `sim-basics.h` and `sim-alu.h`, making it a build-time unit test for simulator arithmetic internals rather than target assembly execution.
