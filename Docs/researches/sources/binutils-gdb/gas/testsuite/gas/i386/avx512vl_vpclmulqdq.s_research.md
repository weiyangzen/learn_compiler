# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl_vpclmulqdq.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl_vpclmulqdq.s`
Purpose: positive test for `AVX512VL+VPCLMULQDQ` on xmm/ymm, including explicit `{evex}` and alias mnemonics. It checks immediate placement, memory operands, disp8 scaling, and alias expansion such as `vpclmulhqhqdq` for both widths and both syntaxes. Study note: this file complements the zmm AVX512F file by showing VL-specific acceptance and EVEX-forced forms.
