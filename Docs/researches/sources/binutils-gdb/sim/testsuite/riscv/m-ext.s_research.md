# Research: sources/binutils-gdb/sim/testsuite/riscv/m-ext.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/riscv/m-ext.s`
Purpose: ensures RV32/RV64 M-extension instructions execute without faults. Important configuration is `.option arch, +m`; the test intentionally ignores result values and only reaches `pass` if all instructions decode and retire. Risk: good for availability, weak for correctness.
