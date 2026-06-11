# Research: sources/bpf-next/drivers/md/dm-io-rewind.c

Source group: `group-002079-073ab4711043`
Grouped report: `Docs/researches/groups/group-002079-073ab4711043_research.md`

## `sources/bpf-next/drivers/md/dm-io-rewind.c`
- Purpose: rewinds a split/cloned bio’s iterator state so device-mapper can reconstruct an original bio view after partial processing.
- Important symbols/configuration:
  - `dm_bvec_iter_rewind()` rewinds a `bvec_iter` across `bio_vec` boundaries.
  - `dm_bio_integrity_rewind()` rewinds integrity payload iteration when `CONFIG_BLK_DEV_INTEGRITY` is enabled.
  - `dm_bio_crypt_dun_decrement()` / `dm_bio_crypt_rewind()` rewind inline-encryption DUN state when `CONFIG_BLK_INLINE_ENCRYPTION` is enabled.
  - `dm_bio_rewind()` coordinates integrity, crypto, and data iterator rewinding.
  - Exported behavior point is `dm_io_rewind(struct dm_io *io, struct bio_set *bs)`.
- Dependencies:
  - `bio`, `blk-integrity`, `blk-crypto`, and DM core’s `struct dm_io`.
- Integration role:
  - Clones `io->orig_bio`, rewinds it to the pre-split position, trims it to `io->sectors`, re-chains it to the original bio, and fixes `__bi_remaining`.
  - This is support code for DM split-and-process flows, not a standalone subsystem.
- Risks:
  - Assumes caller preserved a fixed end sector and manually restores final size; misuse can corrupt iterator state.
  - Integrity and crypto rewinds are compile-time-conditional, so behavior differs by kernel config.
  - `WARN_ONCE` shows boundary underflow defense, but logic still relies on correct `bytes` accounting from callers.
- Study notes:
  - Read `dm_io_rewind()` first; the rest are narrowly scoped helpers.
  - The key subtlety is that rewinding must keep data, integrity metadata, and encryption counters consistent.
