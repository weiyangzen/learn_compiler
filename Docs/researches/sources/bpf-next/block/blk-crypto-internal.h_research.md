# Research: sources/bpf-next/block/blk-crypto-internal.h

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-crypto-internal.h`
- Purpose: internal blk-crypto interface layer tying request/BIO helpers, profile/keyslot APIs, fallback hooks, and config-dependent stubs together.
- Important symbols/config: `struct blk_crypto_mode`, `blk_crypto_modes[]`, mergeability helpers (`bio_crypt_ctx_*`), request helpers (`blk_crypto_rq_*`), BIO helpers (`bio_crypt_advance()`, `bio_crypt_free_ctx()`), fallback entrypoints (`blk_crypto_fallback_bio_prep()`, `blk_crypto_fallback_start_using_mode()`), `CONFIG_BLK_INLINE_ENCRYPTION` and `CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK`.
- Dependencies: `bio`, `request`, `blk_crypto_profile`, and compile-time feature flags; many helpers collapse to permissive or failing stubs when inline encryption is disabled.
- Integration role: central private header for the block crypto implementation files and callers in request assembly/merge paths.
- Risks: behavior changes significantly by Kconfig; callers must understand when helpers are no-ops versus real resource management, especially around keyslot acquisition/release and merge checks.
- Study notes: use this file as the map of the subsystem: it shows which operations are core, which are optional fallback, and which are request-path hooks.
