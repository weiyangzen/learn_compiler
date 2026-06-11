# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector-csr.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-vector-csr.s`
Purpose: tests T-Head-prefixed vector CSR names in `csrr/csrw`. Important detail: it intentionally writes to `th.vl`, `th.vtype`, and `th.vlenb`, commented as read-only, so assembler acceptance is about CSR naming/encoding rather than privilege policy. Integration role is CSR alias table coverage for vendor-prefixed names.
