# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl_gfni.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl_gfni.s`
Purpose: positive test for 32-bit `AVX512VL+GFNI` affine and multiply instructions on xmm/ymm widths. It covers immediate operands, masks, zeroing, memory operands, broadcasts on the affine forms, and both syntaxes, making it a parser and EVEX tuple check. Risks are operand-order mistakes and broadcast acceptance on only the intended mnemonics.
