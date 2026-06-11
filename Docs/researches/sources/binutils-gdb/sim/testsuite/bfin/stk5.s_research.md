# Research: sources/binutils-gdb/sim/testsuite/bfin/stk5.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/stk5.s`
C-style calling-convention test: `_foo` pushes two scalar arguments (`0x1234`, `0xdead`) and calls `_printf`, which reads them back at `[FP + 8]` and `[FP + 12]`. This is a compact ABI regression for argument placement and frame setup/teardown; if stack growth, `LINK`, or word-size handling is wrong, this file should fail immediately.
