# Research: sources/bpf-next/include/vdso/math64.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/math64.h`
Purpose: small 64-bit math helpers for vDSO code, with int128 and fallback implementations. Important symbols are `__iter_div_u64_rem()` and `mul_u64_u32_add_u64_shr()`; study both branches because overflow behavior and shift assumptions differ.
