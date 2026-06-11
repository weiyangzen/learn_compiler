# Research: sources/bpf-next/drivers/md/dm-bufio.c

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-bufio.c`
- Purpose: device-mapper buffered I/O/cache layer for block-sized metadata-style access. It owns buffer allocation, cache lookup/eviction, read/write submission, dirty tracking, shrinker integration, and exported client APIs such as `dm_bufio_read()`, `dm_bufio_new()`, `dm_bufio_prefetch()`, `dm_bufio_release()`, and dirty/flush helpers.
- Important symbols/configuration: `struct dm_buffer`, `struct dm_buffer_cache`, `struct dm_bufio_client`; state bits `B_READING/B_WRITING/B_DIRTY`; clean vs dirty LRUs (`LIST_CLEAN`, `LIST_DIRTY`); memory policy constants like `DM_BUFIO_MEMORY_PERCENT`, `DM_BUFIO_VMALLOC_PERCENT`, `DM_BUFIO_WRITEBACK_RATIO`, `DM_BUFIO_DEFAULT_RETAIN_BYTES`; allocation modes `DATA_MODE_*`; module params expose cache sizing and allocation accounting.
- Dependencies: Linux block layer and bio API, `dm-io`, rbtrees, workqueues, shrinker API, jump labels, and device-mapper helpers from `dm.h`. Per-block cache indexing uses hashed lock sharding (`dm_hash_locks_index()` / `dm_num_hash_locks()`).
- Integration role: foundational cache used by other DM metadata code. It combines fast lookup via per-shard rbtrees with approximate LRU/clock eviction, plus a dual locking model (`mutex`/`rwsem` vs `spinlock`/`rwlock`) for `DM_BUFIO_CLIENT_NO_SLEEP`.
- Risks: concurrency is subtle across client lock, per-tree locks, hold counts, LRU cursor invalidation, and state-bit memory barriers. Error handling frees “bad” buffers opportunistically on release. The no-sleep path cannot wait on I/O, so eviction behavior differs. Visible code smell: `dm_bufio_issue_discard()` uses `block_to_sector(c, count)` for `io_reg.count`, which also adds `c->start`; that looks wrong for a length conversion.
- Study notes: the local `lru_*` implementation is a clock algorithm, not a classic LRU. Writeback is batched through temporary `write_list`s and `blk_plug`. Global cleanup is approximate across all clients, while per-client reclaim is shrinker-driven.
