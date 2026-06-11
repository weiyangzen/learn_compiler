# Research: sources/bpf-next/drivers/crypto/inside-secure/safexcel_hash.c

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel_hash.c`
Purpose: asynchronous hash/HMAC/MAC driver layer for Safexcel hardware. It manages streaming hash state, block caching, context record reuse/invalidation, fallback algorithms, and Linux `ahash` registrations.

Important symbols/configuration:
- `struct safexcel_ahash_ctx`: per-algorithm context with hardware algorithm ID, HMAC/MAC flags, fallback handles, and precomputed pads/state.
- `struct safexcel_ahash_req`: per-request streaming state: total length, processed length, cached tail blocks, digest mode, intermediate state, DMA bookkeeping, and control booleans (`finish`, `hmac`, `xcbcmac`, `needs_inv`, etc.).
- `safexcel_hash_token()` and `safexcel_context_control()`: encode the hash command descriptors and continuation/finalization state.
- `safexcel_ahash_cache()`, `safexcel_ahash_update()`, `safexcel_ahash_final()`: implement the streaming state machine.
- `__safexcel_hmac_setkey()`/`safexcel_hmac_setkey()`: shared HMAC-pad precompute; this is also consumed by cipher AEAD code.
- Registered algorithms include SHA1/224/256/384/512, MD5, SM3, HMAC variants, CBC-MAC/XCBC/CMAC, SHA3 and HMAC-SHA3.

Dependencies:
- Linux `ahash`/`shash` APIs, AES helpers, hash constants for zero-message digests, DMA and scatterlist APIs.
- Safexcel core APIs for descriptor submission, completion, and context invalidation.
- Fallback crypto implementations, especially for SHA3/HMAC-SHA3 and some MAC setup flows.

Integration role:
- Provides the hardware hash family and the shared HMAC pad-precompute service used by AEAD authenc setup.
- Bridges Linux streaming `ahash` semantics onto the descriptor engine, including export/import state support.

Risks:
- The request state machine is complex: correctness depends on `len`, `processed`, cache contents, and flags staying consistent across update/final/import/export.
- HMAC zero-length handling is special-cased and manually pads a synthetic block.
- SHA3 support is hybrid: hardware fast path for direct non-empty digest, fallback once update/import/export/zero-length cases appear.
- Context invalidation logic compares live context-record contents against desired state; stale or mismatched continuation state can corrupt results.
- CBC-MAC/XCBC/CMAC key derivation and padding are hand-implemented and sensitive to endian/XOR details.

Study notes:
- For normal hashes, follow `*_init()` -> `safexcel_ahash_update()` -> `safexcel_ahash_enqueue()` -> `safexcel_ahash_send_req()` -> `safexcel_handle_req_result()`.
- SHA3 code is worth reading separately because it largely bypasses the normal streaming path once fallback is activated.
- `safexcel_hmac_setkey()` is a cross-file integration point with `safexcel_cipher.c`.
