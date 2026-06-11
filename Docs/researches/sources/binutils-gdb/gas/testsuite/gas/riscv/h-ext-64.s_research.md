# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/h-ext-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/h-ext-64.s`
Purpose: RV64 hypervisor-extension sweep, extending the RV32 set with `hlv.wu`, `hlv.d`, and `hsv.d`. Integration role is XLEN-sensitive H support. Risk is encoding overlap or accidental acceptance of RV64-only forms on RV32.
