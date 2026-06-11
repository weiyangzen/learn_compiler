# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mem-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-mem-fail.s`
Purpose: negative validator corpus for CORE-V memory instructions. It tests invalid destination/source/base operand types and signed offset bounds for load/store, post-increment, and register-register addressing forms. Integration role is custom addressing-mode validation; risk is parser ambiguity because these mnemonics have many operand layouts.
