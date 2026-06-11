# Research: sources/bpf-next/drivers/md/md-bitmap.c

Source group: `group-002093-c94e980112c2`
Grouped report: `Docs/researches/groups/group-002093-c94e980112c2_research.md`

## `sources/bpf-next/drivers/md/md-bitmap.c`
- Purpose: classic MD bitmap implementation. It tracks dirty/resync-needed array regions in memory and on disk so recovery can be partial instead of full-array.
- Important symbols:
  - `bitmap_counter_t` plus `NEEDED_MASK`, `RESYNC_MASK`, `COUNTER_MAX`: each chunk uses a 16-bit counter with embedded `resync-needed` and `resync-active` bits.
  - `struct bitmap_page`: per-page in-memory counter storage, including `hijacked` fallback when page allocation fails.
  - `struct bitmap`: top-level state for counters, backing storage, daemon timing, pending writes, sysfs hooks, and cluster slot.
  - `md_bitmap_checkpage()`, `md_bitmap_get_counter()`: lazy allocation / lookup of chunk counters.
  - `bitmap_start_write()/bitmap_end_write()`, `bitmap_start_sync()/bitmap_end_sync()`: main fast-path and resync-path state transitions.
  - `bitmap_daemon_work()`, `__bitmap_unplug()`: periodic cleanup and writeback.
- Configuration and storage:
  - Supports internal bitmap-on-metadata-area and bitmap-file backing; file support is conditional on `CONFIG_MD_BITMAP_FILE`.
  - Superblock format is read/written through `bitmap_update_sb()`, `md_bitmap_read_sb()`, `md_bitmap_new_disk_sb()`.
  - Clustered MD uses per-node slot offsets and cooperates with `md_cluster_*`.
- Dependencies:
  - Core MD APIs from `md.h`, on-disk format/API from `md-bitmap.h`, cluster hooks from `md-cluster.h`.
  - Block/page/buffer-head helpers, workqueues, waitqueues, RCU iteration over `md_rdev`.
- Integration role:
  - Registers two MD submodules: `bitmap_none_ops` and real `bitmap_ops`.
  - Exposes the bitmap behavior through `struct bitmap_operations`, including sysfs groups under `bitmap/`.
  - Participates in array load, write accounting, resync bookkeeping, reshape/resize, and clustered bitmap copy/sync.
- Risks:
  - Locking is intricate: spinlocks, waitqueues, workqueues, RCU, and explicit sleep inside `md_bitmap_checkpage()`.
  - The `hijacked` page-pointer fallback is memory-frugal but easy to misunderstand and has cluster-specific restrictions.
  - On-disk placement validation in `__write_sb_page()` is safety-critical; bad offsets can overlap data/metadata.
  - Error handling degrades to `BITMAP_STALE` / `BITMAP_WRITE_ERROR`; once kicked, behavior changes to full recovery semantics.
  - Resize and clustered slot-copy paths are complex and can silently broaden recovery scope.
- Study notes:
  - The key mental model is counter lifecycle: `0` clean, `1` disk bit only, `2+` active/pending writes, plus `NEEDED/RESYNC` overlay bits.
  - Read in lifecycle order: `__bitmap_create()` -> `bitmap_load()` -> write path -> daemon/unplug -> `bitmap_flush()`/`bitmap_destroy()`.
  - Separate “memory counters” from “disk bits”: the daemon bridges them lazily.
