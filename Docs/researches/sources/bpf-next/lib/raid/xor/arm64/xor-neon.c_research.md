# Research: sources/bpf-next/lib/raid/xor/arm64/xor-neon.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm64/xor-neon.c`
- AArch64 vector backend implementing NEON XOR for 2-5 inputs and an `eor3`-accelerated path for 3-5 inputs using SHA3 extension instructions.
- `__DO_XOR_BLOCKS(neon_inner, ...)` and `__DO_XOR_BLOCKS(eor3_inner, ...)` generate dispatchers; dependencies are NEON intrinsics, `ARM64_ASM_PREAMBLE`, and `xor-neon.h`. Risks are fixed 64-byte loop granularity (`sizeof(uint64x2_t) * 4`) and feature-sensitive inline asm in `eor3()`.
