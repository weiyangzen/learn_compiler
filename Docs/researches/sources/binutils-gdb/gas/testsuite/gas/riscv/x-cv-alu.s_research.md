# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-alu.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-alu.s`
Purpose: positive coverage for CORE-V ALU extension instructions, including saturating adds/subs, clip/extract variants, min/max, sign/zero extensions, and pseudos like `cv.sle/sleu`. Dependencies are x-cv opcode tables and immediate range checks. Study note: the file intentionally samples low/mid/high immediate values (0, small, 31) to hit all valid edges.
