# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-5.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-5.s`
Purpose: aggregates several AVX-512 full-width feature fragments under AVX10.1. Important config/symbols: includes `avx512bitalg.s`, `avx512cd.s`, `avx512ifma.s`, `avx512vbmi.s`, `avx512vbmi2.s`, `avx512vnni.s`, `avx512_bf16.s`, `avx512_vpopcntdq.s`, with repeated `.att_syntax prefix`. Dependencies/integration: broad feature-inheritance test for AVX10.1. Risks/study notes: syntax resets suggest stateful include fragments; debugging usually requires opening the included sources.
