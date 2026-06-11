# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/shamt-32.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/shamt-32.s`
Purpose: shift-immediate boundary test on RV32, both without and with compressed mode enabled. It intentionally includes edge and out-of-range-looking shamt values (0, 31, 32, 63) for `slli/srli/srai`. Integration role is immediate validation and possible alias/compressed interaction; study note: expectations likely distinguish accepted source syntax from backend diagnostics in companion outputs.
