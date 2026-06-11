# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32i.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32i.s`
Purpose: verifies arch attribute emission for `rv32i` in combination with PIC addressing expansion. Using `la a0, foo` under `.option pic` forces code generation consistent with the declared ISA. Risk is mismatch between file attributes and chosen relocations/macros.
