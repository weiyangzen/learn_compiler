# Research: sources/bpf-next/fs/netfs/buffered_write.c

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/buffered_write.c`
- Purpose: buffered/pagecache write path for netfs, including streaming-write optimizations, partial-folio tracking, optional writethrough behavior for sync writes, and mmap write-fault support.
- Important symbols:
  - Folio grouping/private tagging: `__netfs_set_group()`, `netfs_set_group()`.
  - Folio acquisition and inode-size update: `netfs_grab_folio_for_write()`, `netfs_update_i_size()`.
  - Main write engine: `netfs_perform_write()`.
  - Public entry points: `netfs_buffered_write_iter_locked()`, `netfs_file_write_iter()`, `netfs_page_mkwrite()`.
- Dependencies/integration:
  - Uses folio private state both for `netfs_group` and `netfs_folio` dirty-range metadata.
  - Integrates with writeback (`writeback_control`, `balance_dirty_pages_ratelimited_flags`, `filemap_write_and_wait_range`), cache invalidation/update (`fscache_update_cookie`), and netfs writethrough helpers (`netfs_begin_writethrough`, `netfs_advance_writethrough`, `netfs_end_writethrough`).
  - Calls optional inode ops such as `update_i_size`, `post_modify`, `check_write_begin`.
- Risks:
  - Mixed use of folio private data for sentinel/group/info states is subtle; transitions between `NETFS_FOLIO_COPY_TO_CACHE`, `netfs_group`, and `netfs_folio` need exact handling.
  - Streaming writes can force flush/retry cycles when writes are discontiguous or a different group is encountered.
  - Sync-write path combines pagecache population with writethrough issuance; ordering and cleanup are easy places for bugs.
- Study notes:
  - This code optimizes for avoiding unnecessary read-modify-write, but deliberately falls back to prefetch/RMW when caching, readable fds, or partial state make streaming unsafe.
  - `netfs_page_mkwrite()` enforces group consistency for mmap writers by flushing incompatible folios before granting writable access.
