# Research: sources/bpf-next/fs/netfs/direct_write.c

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/direct_write.c`
- Purpose: unbuffered/direct write path to server, serialized per-subrequest to avoid holes on partial failure, with sync and async variants.
- Important symbols:
  - Completion/cleanup: `netfs_unbuffered_write_done()`.
  - Collection: `netfs_unbuffered_write_collect()`.
  - Main engine: `netfs_unbuffered_write()`.
  - Async worker: `netfs_unbuffered_write_async()`.
  - Public entry points: `netfs_unbuffered_write_iter_locked()`, `netfs_unbuffered_write_iter()`.
- Dependencies/integration:
  - Depends on `netfs_prepare_write()`, stream ops (`prepare_write`, `issue_write`), retry hooks (`retry_request`, `netfs_reissue_write`), and request/subrequest state bits.
  - Integrates with VFS direct-I/O coordination (`inode_dio_begin/end`), pagecache invalidation/writeback before DIO, and FS-Cache invalidation on DIO write.
- Risks:
  - Serial dispatch is correctness-driven: it prevents ENOSPC-style gaps but sacrifices concurrency; retry handling rewinds iterators and mutates subrequest state in place.
  - Async path queues a worker and completes through `ki_complete`; reference ownership is easy to get wrong.
  - Multiple TODOs indicate missing bounce-buffer/encryption/compression expansion support in the visible code.
- Study notes:
  - The DIO wrapper invalidates clean pagecache before issuing writes so later buffered reads fetch fresh server data.
  - `zero_point` is advanced on DIO writes before issuing them, affecting later buffered-read zero-fill decisions.
