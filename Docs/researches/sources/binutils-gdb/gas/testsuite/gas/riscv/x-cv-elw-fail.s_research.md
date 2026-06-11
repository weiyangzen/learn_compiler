# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-elw-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-elw-fail.s`
Purpose: negative test for CORE-V `cv.elw`, covering out-of-range signed offsets and invalid register numbers. Integration role is immediate/register validation for this custom load form. Risk is weak bounds checking on a nonstandard instruction.
