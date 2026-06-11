# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/m-ext.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/m-ext.s`
Purpose: positive M/Zmmul coverage for multiply/divide/rem operations with RV64 gating for `*w` forms and conditional exclusion of divide/rem when `zmmul` is defined. Dependencies are preprocessor symbols `zmmul` and `rv64`. Integration role is extension feature partitioning; risk is accidental exposure of divide ops under Zmmul-only configs.
