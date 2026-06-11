# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/odd-padding.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/odd-padding.s`
Purpose: padding/alignment test when text contains odd byte counts between instructions. `nop`, `.byte 0`, another `nop`, then `.p2align 2` stresses how the assembler fills to preserve instruction alignment. Risk is disassembler-visible garbage or misaligned return sequence.
