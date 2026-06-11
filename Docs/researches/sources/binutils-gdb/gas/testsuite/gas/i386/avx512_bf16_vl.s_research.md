# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16_vl.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16_vl.s`
Purpose: AVX512 BF16 VL positive coverage for XMM/YMM widths. Important config/symbols: `vcvtne2ps2bf16` in xmm/ymm forms, `vcvtneps2bf16` with x/y aliases, `vdpbf16ps`, masks, broadcasts, and displacement boundaries in both syntaxes. Dependencies/integration: validates width-specific BF16 operand rules below ZMM size. Risks/study notes: alias mnemonics and broadcast spellings are the main details to study here.
