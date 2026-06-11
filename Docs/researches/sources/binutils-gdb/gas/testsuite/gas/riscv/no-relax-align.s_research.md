# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-align.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-align.s`
Purpose: similar non-relax alignment test but with `norvc`, so all instructions are 4-byte and alignment should be simpler. Integration role is padding emission policy under `norelax`. Risk is inconsistent alignment strategy between compressed and non-compressed modes.
