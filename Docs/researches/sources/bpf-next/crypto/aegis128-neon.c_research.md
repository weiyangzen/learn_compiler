# Research: sources/bpf-next/crypto/aegis128-neon.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aegis128-neon.c`
Thin SIMD wrapper layer around the NEON inner functions. It performs feature detection and ensures calls execute inside `scoped_ksimd()` regions.

Important symbols: `crypto_aegis128_have_simd()`, `crypto_aegis128_init_simd()`, `crypto_aegis128_update_simd()`, `crypto_aegis128_encrypt_chunk_simd()`, `crypto_aegis128_decrypt_chunk_simd()`, and `crypto_aegis128_final_simd()`.

Dependencies are ARM CPU feature helpers and `asm/simd.h`. Integration-wise, the generic AEGIS core calls these wrappers when the static key/capability path says SIMD is usable.

Risks/study notes: on non-AES ARM64, `have_simd()` still returns true, relying on the inner fallback path. The global `aegis128_have_aes_insn` flag is initialized here and consumed by the inner implementation.
