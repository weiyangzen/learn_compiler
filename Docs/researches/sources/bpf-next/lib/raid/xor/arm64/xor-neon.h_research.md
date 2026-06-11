# Research: sources/bpf-next/lib/raid/xor/arm64/xor-neon.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm64/xor-neon.h`
- Header declaring the two AArch64 SIMD dispatch functions: `xor_gen_neon_inner()` and `xor_gen_eor3_inner()`.
- Its only role is linkage between `xor-neon.c`, glue code, and arch init; no policy or validation is present.
