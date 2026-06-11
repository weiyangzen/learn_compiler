# Research: sources/bpf-next/crypto/aegis128-core.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aegis128-core.c`
Generic AEGIS-128 AEAD implementation plus optional SIMD-backed fast path selection. It provides the algorithm state machine, AD handling, chunk encryption/decryption, final tag generation, and algorithm registration.

Important symbols: `struct aegis_state`, `crypto_aegis128_init()`, `crypto_aegis128_process_ad()`, `crypto_aegis128_process_crypt()`, `crypto_aegis128_final()`, and the two registered `aead_alg` objects (`aegis128-generic`, `aegis128-simd`). `have_simd` is a static key used to cheaply gate SIMD dispatch.

Dependencies include AEAD core, scatterwalk, skcipher walk helpers, and the SIMD wrapper API declared in `aegis.h`. The implementation supports partial final blocks and wipes plaintext on authentication failure.

Risks/study notes: decrypt failure handling intentionally re-walks output and zeroes it, matching the security comment in the file. `setauthsize` only accepts 8..16 bytes. SIMD and generic paths must remain behaviorally identical, especially around partial blocks and tag verification.
