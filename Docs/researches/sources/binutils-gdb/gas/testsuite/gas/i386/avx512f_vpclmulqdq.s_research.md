# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vpclmulqdq.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vpclmulqdq.s`
Purpose: positive GAS test for 32-bit EVEX `vpclmulqdq` and its mnemonic aliases under `AVX512F+VPCLMULQDQ`. Important symbols are `_start`, the immediate form, alias forms like `vpclmulhqhqdq`, and both AT&T/Intel syntaxes. Integration role is encoder/parser coverage for register, memory, and disp8-compressed addressing; risk focus is operand-order bugs, immediate placement, and EVEX disp8 scaling regressions.
