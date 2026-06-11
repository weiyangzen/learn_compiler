# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/relax-align-2.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/relax-align-2.s`
Purpose: alignment/relaxation coverage with both compressed and non-compressed code, mixed raw data (`.insn`, `.hword`, `.byte`), section pushes, and functions before/after aligned boundaries. Integration role is relaxed padding selection and section-local state tracking. Risk is that alignment changes when instruction widths relax, especially across section switches.
