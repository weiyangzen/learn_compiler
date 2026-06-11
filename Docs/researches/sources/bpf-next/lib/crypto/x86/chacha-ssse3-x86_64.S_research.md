# Research: sources/bpf-next/lib/crypto/x86/chacha-ssse3-x86_64.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/chacha-ssse3-x86_64.S`
- Purpose: SSSE3 ChaCha/HChaCha backend providing 1-block, 4-block, and HChaCha operations plus a reusable local permutation routine.
- Important symbols: local `chacha_permute`; exported `chacha_block_xor_ssse3`, `hchacha_block_ssse3`, `chacha_4block_xor_ssse3`; constants `ROT8`, `ROT16`, `CTRINC`.
- Dependencies/configuration: x86-64 SSSE3, Linux frame macros, partial-tail handling via aligned stack scratch similar to AVX2.
- Integration role: baseline SIMD backend for `x86/chacha.h`; also supplies the only visible optimized HChaCha implementation.
- Risks/study notes: `chacha_permute` consumes `%r8d` as round count, so callers must preload it carefully. The 4-block function transposes state with SSE unpack operations; this is the conceptual precursor to the wider AVX2/AVX512 versions.
