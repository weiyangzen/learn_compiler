# Research: sources/bpf-next/lib/crypto/x86/nh-sse2.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/nh-sse2.S`
- Purpose: SSE2 implementation of NH, used as the baseline x86_64 SIMD backend.
- Important symbols: macro `_nh_stride`; function `nh_sse2`; four pass accumulators mirroring the AVX2 version.
- Dependencies/configuration: SSE2 only; message length still guaranteed to be a multiple of 16 bytes.
- Integration role: fallback SIMD NH path when AVX2 is unavailable but SSE2 is present; keeps the same four-pass output format as `nh_avx2`.
- Risks/study notes: the rotating reuse of `K0`..`K3` across `_nh_stride` invocations is compact but harder to audit than the AVX2 version. Tail handling is simpler because the caller only enters this path for message lengths already aligned to strides.
