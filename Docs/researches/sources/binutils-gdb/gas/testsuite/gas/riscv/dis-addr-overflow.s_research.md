# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-overflow.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-overflow.s`
Purpose: tests disassembler-rendered target addresses near negative-range and wraparound boundaries, including `lui`-based materialization, `jalr`, GP-relative, and zero-relative forms. Important configuration includes `topbase`, `__global_pointer$`, and many precomputed `addr_*` symbols split by RV32/RV64. Integration role is address pretty-printing and relocation interpretation; risk is overflow/wrap bugs differing by XLEN or base register special-casing.
