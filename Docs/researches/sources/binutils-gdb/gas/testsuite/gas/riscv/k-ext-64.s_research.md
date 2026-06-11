# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/k-ext-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/k-ext-64.s`
Purpose: RV64 crypto/bitmanip extension coverage, especially 64-bit-only rotates, AES64, SHA-512, and SM3/SM4 forms. Dependencies are K-extension subfeature tables and immediate validation (`aes64ks1i`, `sm4ed`, `sm4ks`). Risk is extension partitioning mistakes between generic K and RV64-only subsets.
