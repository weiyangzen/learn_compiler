# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/reg-syms.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/reg-syms.s`
Purpose: ensures register names in operand positions are parsed as registers, not as user symbols, across several instruction classes and relocation expressions. Important forms include `%hi(x6)` and `%lo(x8)(x9)`, which would be ambiguous if symbol parsing won. Risk is namespace collisions between registers and symbols in the parser.
