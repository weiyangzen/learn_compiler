# Research: sources/bpf-next/lib/crypto/x86/blake2s-core.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/blake2s-core.S`
- Purpose: SIMD backends for BLAKE2s compression: SSSE3 and AVX512 variants.
- Important symbols: `blake2s_compress_ssse3` and `blake2s_compress_avx512`; constants `.Liv`, `.Lror16`, `.Lror8`, `.Lsigma`, `.Lsigma2`.
- Dependencies/configuration: x86-64 calling convention only in visible code; uses SSSE3 byte shuffles and AVX512 rotate/ternary logic. The ABI comment states only the first three `blake2s_ctx` fields are touched.
- Integration role: low-level compression kernels dispatched from `x86/blake2s.h`.
- Risks/study notes: both functions update `ctx->t` internally by adding `inc` per block, so callers must supply the correct per-block increment semantics. The AVX512 version uses a different sigma table layout (`.Lsigma2`) to match vectorized permutation strategy.
