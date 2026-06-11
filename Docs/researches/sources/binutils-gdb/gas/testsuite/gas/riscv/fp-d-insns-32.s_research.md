# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fp-d-insns-32.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-d-insns-32.s`
Purpose: positive instruction-set sweep for RV32 double-precision FP operations, conversions, loads/stores, fused ops, and rounding-mode forms. Important symbols are label `D` and representative operand edge cases (`x0/x31`, signed immediates, stack/base-address syntaxes, symbol+base loads). Dependencies are D-extension opcode tables and operand validators; risk is missed RV32-only restrictions or memory-immediate range encoding bugs.
