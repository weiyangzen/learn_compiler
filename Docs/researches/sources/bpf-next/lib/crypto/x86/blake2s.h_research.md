# Research: sources/bpf-next/lib/crypto/x86/blake2s.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/blake2s.h`
- Purpose: x86 dispatch wrapper for BLAKE2s compression choosing generic, SSSE3, or AVX512 implementations.
- Important symbols/config: static keys `blake2s_use_ssse3`, `blake2s_use_avx512`; `blake2s_compress()` wrapper; `blake2s_mod_init_arch()`.
- Dependencies: cpufeature helpers, SIMD/FPU APIs, `BLAKE2S_BLOCK_SIZE`, `SZ_4K`, and generic `blake2s_compress_generic`.
- Integration role: page-chunks long compression work so SIMD sections do not monopolize preemption-disabled regions; invokes assembly backends from `blake2s-core.S`.
- Risks/study notes: AVX512 enablement requires AVX, AVX2, AVX512F, AVX512VL, and xfeature availability. The wrapper processes at most one page worth of blocks per FPU section, which is a scheduling/latency design choice worth preserving.
