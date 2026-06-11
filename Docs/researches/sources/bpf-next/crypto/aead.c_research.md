# Research: sources/bpf-next/crypto/aead.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/aead.c`
Core API support for AEAD transforms. It wraps algorithm callbacks with key-state handling, authsize validation, TFM initialization, algorithm registration, and type-specific allocation/spawn helpers.

Important symbols: `crypto_aead_setkey()`, `crypto_aead_setauthsize()`, `crypto_aead_encrypt()/decrypt()`, `crypto_aead_type`, `crypto_alloc_aead()`, `crypto_alloc_sync_aead()`, and `crypto_register_aead()`. `setkey_unaligned()` handles alignment-masked algorithms by copying keys into aligned temporary storage.

Dependencies include `crypto/internal/aead.h`, cryptouser reporting/proc display hooks, and generic alg registration utilities from `internal.h`. The file is the central frontend for all AEAD implementations and templates.

Risks/study notes: decrypt rejects requests shorter than the configured authsize. `crypto_alloc_sync_aead()` forbids async implementations and checks `MAX_SYNC_AEAD_REQSIZE`. AEAD algorithms with large `maxauthsize`, `ivsize`, or `chunksize` are rejected up front in `aead_prepare_alg()`.
