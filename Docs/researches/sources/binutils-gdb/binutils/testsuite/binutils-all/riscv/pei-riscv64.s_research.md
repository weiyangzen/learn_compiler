# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/riscv/pei-riscv64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/riscv/pei-riscv64.s`
Purpose: compiler-generated RISC-V64 function with attributes and CFI. Key symbols/config: `.attribute arch`, `unaligned_access`, `stack_align`, function `main` with standard prologue/epilogue and `.cfi_*`, GCC ident string. Integration: target-specific disassembly/unwind test input. Risks/study: the architecture string and frame rules are as important as the instructions.
