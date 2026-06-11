# Research: sources/bpf-next/drivers/md/bcache/bcache_ondisk.h

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/bcache/bcache_ondisk.h`
- On-disk format definition for bcache metadata: keys, pointers, superblocks, journal entries, priority sets, UUID records, and btree node sets.
- Key symbols: field encoders/decoders (`KEY_FIELD`, `PTR_FIELD`, `MAKE_PTR`, `KEY_*`, `PTR_*`), superblock versions (`BCACHE_SB_VERSION_*`), cache/backing-device flags (`CACHE_SYNC`, `BDEV_CACHE_MODE`, `BDEV_STATE`), and metadata records `struct cache_sb_disk`, `struct jset`, `struct prio_set`, `struct bset`.
- Risks/study notes: this is ABI-critical packed layout code, and `struct cache_sb` is explicitly not layout-identical to `struct cache_sb_disk`, so conversion code must stay deliberate; many other files assume “checksum is first 8 bytes” for metadata records; version constants show both historical compatibility and feature-gated newer formats.
