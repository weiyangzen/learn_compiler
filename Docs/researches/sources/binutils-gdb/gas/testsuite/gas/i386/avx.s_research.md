# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx.s`
Purpose: monolithic 32-bit gas smoke test for VEX-era AVX-family syntax and encoding, in both AT&T and Intel syntaxes. Important config/symbols: `.allow_index_reg`, `_start`, late `.intel_syntax noprefix`, and comment blocks that group cases by operand schema rather than ISA chapter. Dependencies/integration: stresses i386 opcode tables, operand-order rewrites, memory-address parsing, implicit-size/default mnemonic handling, and mixed feature mnemonics like `vaes*`, `vgf2p8*`, `vpclmul*`. Risks/study notes: very broad but hard to localize failures; newer VEX extensions are mixed into a file named `avx.s`, so “AVX” here really means “large VEX instruction surface.”
