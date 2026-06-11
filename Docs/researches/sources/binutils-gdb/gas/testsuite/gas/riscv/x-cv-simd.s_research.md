# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-simd.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-cv-simd.s`
Purpose: exhaustive positive sweep for CORE-V SIMD instructions, sampling valid register numbers broadly and hitting immediate boundary values for each class. Dependencies are x-cv SIMD opcode tables and many specialized immediate-range rules (`-32..31`, `0..63`, lane selectors, etc.). Integration role is the main acceptance corpus for this vendor ISA subset; study note: it is a grammar matrix more than a semantic example program.
