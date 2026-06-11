# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm_vl-inval.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm_vl-inval.s`
Purpose: negative test proving some BMM ops are illegal in XMM VL form. Important config/symbols: only two lines, `vbmacor16x16x16 %xmm1, %xmm2, %xmm3` and `vbmacxor16x16x16 %xmm1, %xmm2, %xmm3`. Dependencies/integration: isolates width-gating errors for VL support. Risks/study notes: tiny but precise; failures are easy to interpret.
