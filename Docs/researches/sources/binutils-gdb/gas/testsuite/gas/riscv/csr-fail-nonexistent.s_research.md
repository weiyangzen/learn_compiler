# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/csr-fail-nonexistent.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-fail-nonexistent.s`
Purpose: negative test for CSR name validation. It enables `+zicsr` then uses `csrr a0, nonexistent`, so GAS must reject unknown CSR identifiers. Integration role is parser/diagnostic coverage; risk is accidental fallback to symbol parsing or numeric acceptance masking bad source.
