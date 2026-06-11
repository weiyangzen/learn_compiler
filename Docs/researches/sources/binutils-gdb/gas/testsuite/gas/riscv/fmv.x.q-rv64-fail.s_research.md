# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fmv.x.q-rv64-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fmv.x.q-rv64-fail.s`
Purpose: negative test for quad-precision move forms on RV64. It emits `fmv.x.q` and `fmv.q.x`, which should be rejected in this configuration. Integration role is instruction availability gating by ISA/XLEN; risk is backend accepting unsupported Q move encodings.
