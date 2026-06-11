# Research: sources/bpf-next/lib/raid/xor/arm64/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm64/xor_arch.h`
- AArch64 XOR init policy: always registers generic scalar backends, then chooses one SIMD backend if NEON exists.
- `cpu_have_named_feature(SHA3)` selects `xor_block_eor3`; otherwise `xor_block_neon`. Integration risk: unlike some other arches, it registers only one SIMD specialization, not both for benchmarking.
