# Research: sources/bpf-next/lib/raid/xor/arm/xor-neon-glue.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm/xor-neon-glue.c`
- ARM NEON glue layer: wraps `xor_gen_neon_inner()` with `kernel_neon_begin()` / `kernel_neon_end()` and exposes `xor_block_neon`.
- Its role is to keep SIMD state management outside the generated/vectorized implementation. Risk: any direct call into `xor_gen_neon_inner()` without this wrapper would violate kernel NEON usage rules.
