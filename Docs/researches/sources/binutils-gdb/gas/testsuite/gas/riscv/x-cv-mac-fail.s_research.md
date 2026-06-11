# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mac-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mac-fail.s`
Purpose: negative tests for CORE-V multiply/accumulate instructions, including wrong operand types, immediate range failures, and non-absolute immediate expressions. It also checks arch gating by including the positive file under plain `rv32i`. Integration role is critical custom-operand validation; risk is high because these mnemonics have many closely related forms with 5-bit immediates.
