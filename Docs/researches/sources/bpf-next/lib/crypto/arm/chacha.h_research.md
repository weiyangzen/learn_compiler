# Research: sources/bpf-next/lib/crypto/arm/chacha.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/chacha.h`
ARM dispatch/header layer for ChaCha and HChaCha. It declares the scalar and NEON backends, defines `use_neon` as a static key, gates SIMD use through `crypto_simd_usable()`, prefers NEON for multi-block work except on Cortex-A5/A7, and falls back to scalar for small buffers or unavailable SIMD. `chacha_doneon()` manages 4-block NEON processing and final single-block handling, while `chacha_crypt_arch()` chunks work into `SZ_4K` segments under `scoped_ksimd()`. Risk is dispatch-policy correctness: state counter advancement is split across helpers, and performance/energy policy depends on CPU-ID filtering.
