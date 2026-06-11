# Research: sources/bpf-next/drivers/md/dm-writecache.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-writecache.c`
- Purpose: full implementation of the `dm-writecache` target, supporting SSD-backed or persistent-memory-backed write caching with metadata journal/superblock, freelist/LRU management, background writeback, flush/discard handling, suspend/resume recovery, and runtime control messages.
- Important symbols/configuration: target-wide constants for watermarks, autocommit, aging, pause behavior, and metadata layout; persistent metadata structs `wc_memory_superblock`/`wc_memory_entry`; `struct wc_entry` tracks cached block mapping and writeback state; `struct dm_writecache` aggregates trees/lists, device/memory mapping, timers, worker threads, dm-io/kcopyd clients, and stats.
- Core mapping logic: `writecache_map_read()` serves reads from cache or remaps to origin; `writecache_map_write()` allocates or reuses cache entries, writes into PMEM directly or remaps to SSD cache blocks, and schedules autocommit/flush; `writecache_map_flush()` and `writecache_map_discard()` special-case flush/discard semantics.
- Persistence/recovery: metadata lives in `memory_map`; PMEM mode uses direct cacheline flushes and ordering barriers, SSD mode mirrors metadata through a dirty bitmap plus async `dm_io`; `writecache_resume()` rebuilds RB tree/LRU/freelist from persisted metadata and resolves duplicates by `seq_count`; `writecache_flush()` commits uncommitted entries and advances superblock sequence.
- Background execution: `writeback_wq` drives `writecache_writeback()` and `writecache_flush_work()`; separate kernel threads handle flush bios and completion processing (`flush_thread`, `endio_thread`); SSD mode uses `dm_kcopyd`, PMEM mode builds and submits bios directly over mapped cache pages.
- Constructor/config surface: `writecache_ctr()` parses mode (`s` or `p`), origin/cache devices, block size, and up to 18 optional args including `start_sector`, watermarks, writeback job cap, autocommit thresholds, `max_age`, `cleaner`, `fua`/`nofua`, `metadata_only`, and `pause_writeback`.
- Dependencies: extensive use of DM target APIs, `dm-io`, `dm-kcopyd`, `dm-io-tracker`, DAX/pmem helpers, workqueues, kthreads, RB trees, timers, biosets, mempools, and optional machine-check-safe copy helpers.
- Integration role: standalone target registered as `"writecache"`, with user-visible table/status/message interface and significant persistence semantics across suspend/resume and reboot.
- Risks: very high complexity and concurrency density. Correctness depends on lock discipline, timer/workqueue coordination, sequence-count ordering, and different PMEM vs SSD commit models. Many error paths mark a persistent target-wide error and wake waiters. Hardware-error handling changes behavior under specific configs.
- Study notes: start with `struct dm_writecache`, then `writecache_ctr()`, `writecache_map_*()`, `writecache_flush()`, `writecache_writeback()`, and `writecache_resume()`. Separate PMEM and SSD mental models early; the file multiplexes both heavily.
