# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-2.s`
Purpose: companion unwind suite with intentionally different `.cfi_offset` ordering for register pairs compared with `unwind-1.s`, especially around `stdw` saves. It keeps the same function/layout structure while perturbing metadata. Integration role is robustness of unwind generation against equivalent but differently ordered CFI. Risk is whether the encoder depends on canonical offset ordering.
