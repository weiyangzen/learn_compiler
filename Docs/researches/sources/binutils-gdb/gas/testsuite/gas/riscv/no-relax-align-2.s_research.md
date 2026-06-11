# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-align-2.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-align-2.s`
Purpose: alignment behavior test with relaxation disabled and compressed instructions enabled. A leading byte plus `.align 4` before `nop` stresses padding emission without linker relaxation rewriting it. Risk is assembler inserting relaxable alignment sequences even when forbidden.
