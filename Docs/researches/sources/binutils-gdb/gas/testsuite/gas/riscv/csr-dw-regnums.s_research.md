# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/csr-dw-regnums.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-dw-regnums.s`
Purpose: exhaustive positive test that `.cfi_offset` accepts named RISC-V CSRs, including aliases and dropped legacy names, while pinning DWARF register numbering. Important symbols/config: `_start`, `.cfi_startproc/.cfi_endproc`, and the encoded rule noted in comments: DWARF regnum = CSR ID + 4096, offset = CSR ID * 4. Integration/deps: exercises GAS RISC-V CSR name tables plus CFI/DWARF emission; risk is silent ABI drift if CSR aliases or numeric mappings change. Study note: this file is effectively a golden ABI map for CSR-to-DWARF numbering.
