# Research: sources/binutils-gdb/sim/testsuite/common/alu-n-tst.h

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/common/alu-n-tst.h`
Parameterized C test template for simulator ALU helpers at width `N`: macro-renamed operators like `OP_ADDC`, `OP_SUBC`, `OP_NEGC` are driven by table data and checked for result, carry/borrow, and overflow. It depends on many width-specific macros supplied by `sim-alu.h`; the main risk is preprocessor complexity, but it is the reusable core of `alu-tst.c`.
