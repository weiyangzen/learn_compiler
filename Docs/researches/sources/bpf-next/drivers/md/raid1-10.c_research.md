# Research: sources/bpf-next/drivers/md/raid1-10.c

Source group: `group-002095-6c1f7d4a716a`
Grouped report: `Docs/researches/groups/group-002095-6c1f7d4a716a_research.md`

## `sources/bpf-next/drivers/md/raid1-10.c`
- Purpose: shared helper code for RAID1/RAID10-style mirrored logic, especially resync-page management, write plugging, read-error accounting, and common read-range/error policy helpers.
- Important symbols/configuration: `RESYNC_BLOCK_SIZE`/`RESYNC_PAGES` size resync I/O; sentinel bio values `IO_BLOCKED` and `IO_MADE_GOOD` encode per-slot state; `struct resync_pages` attaches page arrays plus owning raid bio through `bio->bi_private`; `raid1_submit_write()` and `raid1_add_bio_to_plug()` implement bitmap-aware write submission; `check_decay_read_errors()` and `exceed_read_errors()` enforce time-decayed corrected-read-error thresholds; `raid1_check_read_range()` computes readable subranges around bad blocks; `raid1_should_read_first()` and `raid1_should_handle_error()` centralize policy decisions.
- Dependencies: assumes inclusion inside a RAID personality source that defines `RAID_1_10_NAME` and has MD types, bitmap ops, cluster ops, badblock helpers, and bio submission APIs in scope.
- Integration role: this file is textually included by `raid1.c`, so its helpers are part of the RAID1 implementation rather than a separately compiled unit. It factors out logic likely shared with RAID10 in the larger tree.
- Risks: sentinel pseudo-pointers in `bios[]` require every caller to honor `BIO_SPECIAL()`; `bio->bi_private` is repurposed for resync metadata and must stay consistent across bio reset/reuse; write plugging changes behavior when bitmap is enabled, specifically to avoid submit-time deadlocks with `current->bio_list`; read-error failure policy depends on flags like `REQ_NOWAIT`, `REQ_RAHEAD`, `FailFast`, and `BLK_STS_INVAL`.
- Study notes: these helpers explain many opaque calls in `raid1.c`. In particular, understand `raid1_check_read_range()` before reading read balancing, and `resync_pages` before reading sync/recovery paths.
