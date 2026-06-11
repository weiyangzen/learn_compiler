# Research: sources/bpf-next/drivers/md/dm-integrity.c

Source group: `group-002079-073ab4711043`
Grouped report: `Docs/researches/groups/group-002079-073ab4711043_research.md`

## `sources/bpf-next/drivers/md/dm-integrity.c`
- Purpose: implements the `integrity` device-mapper target, including on-disk superblock/journal formats, metadata tag storage, integrity verification, journal replay, bitmap-assisted recalculation, and inline-integrity mode.
- Important symbols/configuration:
  - On-disk layout: `struct superblock`, `struct journal_entry`, `struct journal_sector`, `SB_FLAG_*`, `SB_VERSION_*`.
  - Main runtime state: `struct dm_integrity_c`; per-bio state: `struct dm_integrity_io`; overlap/range control: `struct dm_integrity_range`.
  - Modes are encoded as chars: `J` journal, `B` bitmap, `D` direct, `R` recovery/read-only-style constraints, `I` inline integrity.
  - Key tunables/defaults: `DEFAULT_INTERLEAVE_SECTORS`, `DEFAULT_JOURNAL_SIZE_FACTOR`, `DEFAULT_BUFFER_SECTORS`, `DEFAULT_JOURNAL_WATERMARK`, `DEFAULT_SYNC_MSEC`, `DEFAULT_MAX_JOURNAL_SECTORS`.
  - Crypto plumbing is split across internal data hashing (`internal_shash`/`internal_ahash`), journal encryption (`journal_crypt` or XOR stream), and journal/superblock MAC (`journal_mac`).
- Dependencies:
  - DM core APIs: `dm_io`, `dm_bufio`, target hooks, `dm_bio_record`, audit logging.
  - Kernel infra: rbtrees, mempools, biosets, workqueues, timers, waitqueues, reboot notifier.
  - Crypto APIs: shash, ahash, skcipher.
- Integration role:
  - Registers `integrity_target` with `ctr/dtr/map/end_io/postsuspend/resume/status/io_hints`.
  - Sits between upper bios and underlying data/meta devices, translating logical sectors to data plus integrity metadata sectors.
  - Uses `dm_bufio` for metadata tags, optional separate metadata device, and journal replay/recalc during resume.
- Risks:
  - Very stateful concurrency: `in_progress` rbtree, `wait_list`, journal trees, async crypto, commit/writer/recalc workqueues, and memory barriers around journal entry visibility.
  - Security-sensitive branches: `dm_integrity_disable_recalculate()` blocks some HMAC recalculation cases unless `legacy_recalculate` is set.
  - Crash consistency depends on correct ordering of journal write, tag write, flush, and replay logic.
  - Inline mode (`SB_FLAG_INLINE`, mode `I`) has a largely separate path with its own payload allocation and end_io verification.
  - Large surface for alignment/size bugs: sectors-per-block, tag sizes, interleave math, bitmap granularity, partial bio acceptance.
- Study notes:
  - Best entry path is `dm_integrity_ctr()` -> `dm_integrity_resume()` -> `dm_integrity_map()`/`dm_integrity_map_inline()` -> `integrity_metadata()` / journal commit path.
  - Core address translation helpers are `get_area_and_offset()`, `get_metadata_sector_and_offset()`, and `get_data_sector()`.
  - Journal lifecycle is split across `integrity_commit()`, `write_journal()`, `integrity_writer()`, `do_journal_write()`, and `replay_journal()`.
  - Bitmap mode reuses journal-backed page storage for dirty/recalc bitmaps (`bbs->bitmap` points into `ic->journal` pages).
