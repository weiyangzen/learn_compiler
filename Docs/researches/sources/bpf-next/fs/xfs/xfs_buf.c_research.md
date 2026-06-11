# Research: sources/bpf-next/fs/xfs/xfs_buf.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf.c`
- Purpose: XFS metadata buffer cache and I/O engine: allocation, lookup, hashing, LRU/shrinker integration, locking, read/write submission, delayed write lists, error handling/retries, buftarg lifecycle, and corruption/staleness handling.
- Important symbols: buffer lifecycle (`xfs_buf_alloc`, `xfs_buf_free`, `xfs_buf_destroy`), cache lookup/insert (`xfs_buf_get_map`, `xfs_buf_lookup`, `xfs_buf_find_insert`), read paths (`xfs_buf_read_map`, `xfs_buf_read_uncached`, readahead), locking (`xfs_buf_lock`, `xfs_buf_trylock`, `xfs_buf_unlock`), submission/completion (`xfs_buf_submit`, `xfs_buf_bio_end_io`, `__xfs_buf_ioend`), delayed write helpers, buftarg init/drain/shrinker routines.
- Dependencies: Linux rhashtable, list_lru, shrinker, bio/block APIs, DAX/device helpers, XFS log and buf-item integration, tmpfs memory-backed buftarg support (`xmbuf_map_backing_mem`).
- Integration role: foundational metadata cache for nearly all on-disk XFS structures and log-driven writeback.
- Risks: state machine is subtle: stale buffers remain hash-visible until reclaimed but are treated specially; async write retry/permanent failure logic can escalate to filesystem shutdown; locking order and LRU/refcount interactions are explicitly constrained; verification hooks are optional in a few paths and revalidation is needed for cached buffers lacking `b_ops`.
- Study notes: the most important concepts are “cached vs uncached buffer”, “stale buffer semantics”, and “async write error escalation”. The comments on lock ordering and shutdown behavior are essential context.
