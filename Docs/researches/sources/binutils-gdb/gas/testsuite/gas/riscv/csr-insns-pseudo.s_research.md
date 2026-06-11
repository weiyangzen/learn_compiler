# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/csr-insns-pseudo.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-insns-pseudo.s`
Purpose: positive coverage for CSR pseudo-instructions and floating-point CSR aliases. Important symbols are the pseudo forms (`rdcycle`, `frcsr`, `fscsr`, `fsrmi`, `fsflagsi`) and comments noting legacy aliases like `frsr`/`fssr`. Dependencies are GAS pseudo-op expansion and CSR alias tables; study note: this is mainly checking canonicalization and operand-shape handling rather than execution semantics.
