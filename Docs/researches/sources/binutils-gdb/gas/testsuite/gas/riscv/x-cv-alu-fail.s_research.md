# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-alu-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-alu-fail.s`
Purpose: negative tests for CORE-V ALU-extension instructions. It first proves the mnemonics must be gated by the right arch, then systematically checks register-vs-immediate type errors and 5-bit immediate range/expression restrictions. Integration role is operand validator robustness; risk is especially around custom instruction families with unusual signed/unsigned immediate rules.
