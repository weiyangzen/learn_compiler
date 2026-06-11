# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/sifive-insns.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/sifive-insns.s`
Purpose: vendor-extension acceptance test for SiFive `xsf*` instruction families under scoped arch enables. It covers vector-crypto/control instructions with mixed immediate, scalar, FP, and vector operands. Integration role is vendor opcode-table isolation; risk is operand-shape regressions because these mnemonics are nonstandard and structurally diverse.
