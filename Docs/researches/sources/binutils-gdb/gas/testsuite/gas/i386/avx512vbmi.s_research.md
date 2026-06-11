# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi.s`
Purpose: validates 32-bit zmm `AVX512VBMI` instructions `vpermb`, `vpermi2b`, `vpermt2b`, and `vpmultishiftqb`. It covers masks, zeroing, memory operands, broadcasts for `vpmultishiftqb`, and disp8 boundaries in both syntaxes; this integrates with EVEX feature gating and tuple-type-specific compression. Study note: only `vpmultishiftqb` gets broadcast cases, so tuple semantics differ across the tested mnemonics.
