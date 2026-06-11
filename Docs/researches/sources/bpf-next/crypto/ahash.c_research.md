# Research: sources/bpf-next/crypto/ahash.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/ahash.c`
Implements the asynchronous hash frontend and also adapts shash algorithms into the ahash API. It handles request walking over scatterlists, sync-vs-async behavior, fallback transforms, export/import state, block-only buffering, and registration helpers.

Important symbols: `crypto_hash_walk_first()/done()`, `shash_ahash_update()/finup()/digest()`, `crypto_ahash_*` entry points, `crypto_ahash_init_tfm()`, `crypto_clone_ahash()`, and `ahash_prepare_alg()`. The `CRYPTO_AHASH_ALG_BLOCK_ONLY` path adds a buffered tail byte-count protocol into req/state storage.

Dependencies include scatterwalk, shash infrastructure, fallback allocation, and hash-common helpers from `hash.h`. Integration-wise, this is the central frontend for all async hashes and for shash exposure through AF_ALG.

Risks/study notes: request mutation is complex in block-only and fallback modes. On-stack async requests are rejected. Export/import behavior differs depending on whether the algorithm supports core-state export; unsupported cases are fenced with `CRYPTO_AHASH_ALG_NO_EXPORT_CORE`.
