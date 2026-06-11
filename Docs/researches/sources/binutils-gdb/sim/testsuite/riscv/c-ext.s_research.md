# Research: sources/binutils-gdb/sim/testsuite/riscv/c-ext.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/riscv/c-ext.s`
Purpose: basic RISC-V compressed-extension smoke test for loads/stores, arithmetic, logic, shifts, jumps, and compressed branches. Important configuration lives in metadata comments (`mach`, `sim(...): --model RV32IC/RV64IC`, linker and assembler `-march`/`-m` flags) and it depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/riscv/testutils.inc) for startup and pass/fail output. Risk is breadth over depth: it proves decode/execute of representative `c.*` ops, not corner cases like illegal encodings or sign-extension subtleties.
