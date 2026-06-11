# Research: sources/bpf-next/block/bio-integrity.c

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/bio-integrity.c`
- Purpose: core implementation of bio integrity metadata allocation, buffer management, user mapping/copying, iterator advancement, trimming, and cloning.
- Important symbols/configuration: `__bio_integrity_action` decides whether a bio needs buffering, checking, and/or zeroing based on op type and `blk_integrity` flags like `BLK_INTEGRITY_NOVERIFY`, `BLK_INTEGRITY_NOGENERATE`, `BLK_INTEGRITY_REF_TAG`, and checksum mode. `integrity_buf_pool` backs fallback page allocations.
- Key logic: `bio_integrity_alloc_buf` allocates inline integrity storage either by kmalloc or mempool fallback; `bio_integrity_setup_default` seeds reference/guard checking; `bio_integrity_map_user` and `bio_integrity_map_iter` pin or copy user metadata into a BIP; `bio_integrity_advance` and `bio_integrity_trim` keep metadata iterators aligned to data progression and bio splitting.
- Dependencies: `blk_integrity` descriptors on the target disk, `bio` iterator helpers, user-page pinning/unpinning, `iov_iter` extraction/copy helpers, and low-level page/segment merge helpers from the block layer.
- Integration role: this is the canonical integrity substrate used by both auto and filesystem wrappers and by generic bio clone/split/advance paths in `bio.c`.
- Risks: user mapping has multiple ownership modes (`BIP_COPY_USER`, pinned pages, bounce buffer), and cleanup paths differ. The read-side copy path stores original user bvecs after the bounce vector, so `bip_max_vcnt` semantics matter. Integrity is explicitly unsupported with encrypted bios here (`WARN_ON_ONCE(bio_has_crypt_ctx(bio))`).
- Study notes: understand the distinction between “attach a BIP structure” (`bio_integrity_alloc/init`) and “allocate backing metadata bytes” (`bio_integrity_alloc_buf`). The map/copy split is also important: direct pinning is preferred, but alignment/segment-count constraints force copying.
