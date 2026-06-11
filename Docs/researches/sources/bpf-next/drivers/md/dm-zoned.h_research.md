# Research: sources/bpf-next/drivers/md/dm-zoned.h

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm-zoned.h`
- Purpose: internal shared header for the `dm-zoned` subsystem. It defines block-size constants, primary structs (`dmz_dev`, `dm_zone`), zone/device flags, lightweight accessors, and cross-file function declarations.
- Important symbols/configuration:
  - Fixed block model:
    - `DMZ_BLOCK_SHIFT = 12`, `DMZ_BLOCK_SIZE = 4096`, sector/block conversion macros, and `dmz_bio_block()/dmz_bio_blocks()`.
  - `struct dmz_dev` stores backing `bdev`, reclaim/metadata links, UUID, capacity, zone geometry, per-device zone counts, and mapped/unmapped lists.
  - `struct dm_zone` stores list placement, owning device, flag bits, activity refcount, zone ID, write pointer in blocks, valid-block weight, mapped chunk, and paired buffer/data zone link.
  - Flag enums:
    - Device flags: `DMZ_BDEV_DYING`, `DMZ_CHECK_BDEV`, `DMZ_BDEV_REGULAR`.
    - Zone flags for type, condition, usage, and internal state: `DMZ_CACHE`, `DMZ_RND`, `DMZ_SEQ`, `DMZ_META`, `DMZ_DATA`, `DMZ_BUF`, `DMZ_RESERVED`, `DMZ_RECLAIM`, `DMZ_SEQ_WRITE_ERR`, `DMZ_RECLAIM_TERMINATE`.
  - Inline helpers:
    - zone predicates like `dmz_is_seq()`, `dmz_is_buf()`, `dmz_seq_write_err()`
    - lifecycle helpers `dmz_activate_zone()`, `dmz_deactivate_zone()`, `dmz_is_active()`
    - chunk arithmetic `dmz_bio_chunk()` and `dmz_chunk_block()`
- Dependencies/configuration:
  - Includes DM core, block layer, kcopyd, locking, workqueue, RB-tree, radix-tree, and shrinker headers.
- Integration role:
  - This is the ABI-like internal contract across `dm-zoned-metadata.c`, `dm-zoned-reclaim.c`, and `dm-zoned-target.c`.
  - Function declarations clearly partition responsibilities: metadata persistence/allocation, reclaim lifecycle, target device checks.
- Risks:
  - Flag definitions use bit positions directly; all code manipulating flags relies on consistent interpretation.
  - `dmz_deactivate_zone()` has side effect of updating reclaim activity timestamp, so it is not a pure refcount decrement.
- Study notes:
  - Use this header as the glossary before reading the three implementation files.
  - The constant 4 KiB block abstraction is foundational: all metadata bitmaps and bio alignment rules derive from it.
