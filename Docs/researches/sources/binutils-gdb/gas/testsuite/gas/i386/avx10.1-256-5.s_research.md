# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-5.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-5.s`
Purpose: aggregates several AVX-512 VL subfeature fragments under AVX10.1/256. Important config/symbols: includes `avx512bitalg_vl.s`, `avx512cd_vl.s`, `avx512ifma_vl.s`, `avx512vbmi_vl.s`, `avx512vbmi2_vl.s`, `avx512vnni_vl.s`, `avx512_bf16_vl.s`, `avx512_vpopcntdq_vl.s`, with repeated `.att_syntax prefix`. Dependencies/integration: validates that many VL feature sets map into AVX10.1/256. Risks/study notes: repeated syntax resets imply included files may mutate parser state; this wrapper is about test hygiene as much as ISA gating.
