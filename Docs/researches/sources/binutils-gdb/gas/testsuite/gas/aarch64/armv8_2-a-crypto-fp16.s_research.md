# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_2-a-crypto-fp16.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_2-a-crypto-fp16.s`
Macro-generated positive matrix for Armv8.2 crypto and FP16 SIMD ops, including SHA-512, SHA-3/AES-adjacent ops, SM3/SM4, and FP16 fused multiply-long families. The key infrastructure is a reusable macro stack (`print_gen4reg`, `gen*iter*`) that expands operand cross-products cleanly; this integrates as high-volume encoder coverage, with the main risk being macro complexity obscuring which exact forms are intended.
