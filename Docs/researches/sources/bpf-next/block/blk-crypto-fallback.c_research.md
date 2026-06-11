# Research: sources/bpf-next/block/blk-crypto-fallback.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-crypto-fallback.c`
- Purpose: software fallback for inline encryption using the kernel crypto API when hardware inline encryption is unavailable.
- Important symbols/config: module params `num_prealloc_bounce_pg`, `num_keyslots`, `num_prealloc_fallback_crypt_ctxs`; `bio_fallback_crypt_ctx`; fallback keyslot state in `blk_crypto_fallback_keyslot`; write path `blk_crypto_fallback_encrypt_bio()`, read path `blk_crypto_fallback_decrypt_endio()`/`blk_crypto_fallback_decrypt_bio()`, init path `blk_crypto_fallback_init()` and per-mode setup `blk_crypto_fallback_start_using_mode()`.
- Dependencies: crypto API `crypto_sync_skcipher`, blk-crypto profile/keyslot API, bioset/mempool/page-pool allocation, workqueue-based deferred decryption, blkg association cloning for encrypted bounce BIOs.
- Integration role: `blk_crypto_fallback_bio_prep()` transforms encrypted BIOs into ordinary BIOs for the rest of the stack: WRITE submits encrypted bounce BIOs, READ rewrites `bi_end_io` to decrypt in a workqueue after completion.
- Risks: memory pressure and deadlock avoidance drive heavy preallocation; partial encryption failures unwind through synthetic completion paths; correctness depends on preserving the original `bvec_iter` across BIO splitting and on DUN increments matching per-data-unit processing.
- Study notes: follow the two separate lifecycles: WRITE clones/encrypts/submits new BIOs; READ keeps the BIO in place and defers in-place decryption from endio. The keyslot model intentionally mimics single-context hardware slots.
