# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bitmanip-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-bitmanip-fail.s`
Purpose: negative validator test for CORE-V bit-manip instructions. It checks illegal register numbers, bad bit-range endpoints, invalid widths, and malformed register-form variants. Integration role is strict operand/range enforcement; risk is custom bitfield instructions silently accepting nonsensical widths.
