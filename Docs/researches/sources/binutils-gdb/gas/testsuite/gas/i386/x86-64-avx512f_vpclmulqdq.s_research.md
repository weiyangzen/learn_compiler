# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vpclmulqdq.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vpclmulqdq.s`
Purpose: 64-bit GAS acceptance/encoding test for EVEX `vpclmulqdq` with `AVX512F,VPCLMULQDQ`. Important items are `_start`, the switch to `.intel_syntax noprefix`, immediate-control forms, indexed memory operands, `Disp8` edge cases, and alias mnemonics like `vpclmulhqhqdq`. Dependency/integration role: exercises the i386 assembler’s AVX-512 parser and operand-order handling in both syntaxes; risk/study note: coverage is positive-only and focused on encoding shapes rather than diagnostics.
