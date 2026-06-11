# Research: sources/bpf-next/block/blk-crypto.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-crypto.c`
- Purpose: top-level blk-crypto implementation for BIO/request crypto context handling, key initialization, config support checks, fallback dispatch, and ioctl wrappers for wrapped-key operations.
- Important symbols/config: `blk_crypto_modes[]`, mempool-backed `bio_crypt_ctx` init, context APIs (`bio_crypt_set_ctx()`, `__bio_crypt_clone()`, `__bio_crypt_free_ctx()`), DUN math (`bio_crypt_dun_increment()`, `bio_crypt_dun_is_contiguous()`), request prep/keyslot helpers, submission decision point `__blk_crypto_submit_bio()`, key lifecycle (`blk_crypto_init_key()`, `blk_crypto_start_using_key()`, `blk_crypto_evict_key()`), ioctl handlers.
- Dependencies: blk-crypto profile/internal header, mempool/slab allocation, block-device native capability checks, optional fallback module, and userspace ABI structs/constants for key import/generate/prepare ioctls.
- Integration role: glue between filesystems/block users that tag BIOs with encryption context and the underlying native or fallback encryption mechanisms.
- Risks: key validation is strict on mode/key type/size/data-unit size; fallback only supports raw keys; ioctl paths handle sensitive buffers and must zero temporary key material on all exits.
- Study notes: the important branch is native support vs fallback in `__blk_crypto_submit_bio()` and `blk_crypto_start_using_key()`. Request mergeability depends on DUN continuity, not just key equality.
