# Research: sources/bpf-next/fs/fuse/file.c

Source group: `group-003586-3d68c729cfc2`
Grouped report: `Docs/researches/groups/group-003586-3d68c729cfc2_research.md`

## `sources/bpf-next/fs/fuse/file.c`
- Purpose: regular-file open/read/write/mmap/fsync/flush/locking/poll/fallocate/copy_file_range/writeback implementation for FUSE, including page-cache IO, direct IO, passthrough arbitration, and async request completion.
- Important symbols/config:
  - `fuse_file_alloc()`, `fuse_file_open()`, `fuse_do_open()`, `fuse_finish_open()`, `fuse_file_release()` manage `struct fuse_file` lifetime and server `OPEN`/`RELEASE`.
  - `fuse_file_operations` and `fuse_file_aops` are the main integration tables for VFS and address-space ops.
  - `struct fuse_io_priv` + `fuse_aio_complete()` aggregate split async DIO/read/write request completion.
  - `fuse_writepage_args`, `fuse_flush_writepages()`, `fuse_writepages()` implement buffered writeback queuing and sync-bucket coordination.
- Dependencies:
  - Uses shared types/utilities from `fuse_i.h`: `struct fuse_args`, `struct fuse_io_args`, `fuse_direct_io()`, `fuse_set_nowrite()`, `fuse_release_nowrite()`, `fuse_flush_times()`, `fuse_write_update_attr()`, passthrough/DAX/iomode helpers.
  - Relies on iomap for folio-granular reads/writes/writeback, and on VFS page cache helpers for splice, mmap, buffered IO, readahead, and direct-write fallback.
- Integration role:
  - Open path negotiates server file handles and mode flags like `FOPEN_DIRECT_IO`, `FOPEN_KEEP_CACHE`, `FOPEN_STREAM`, then selects cached/direct/passthrough/DAX behavior in `fuse_file_read_iter()` and `fuse_file_write_iter()`.
  - Buffered reads use iomap-driven folio fills and readahead batching; short reads can shrink perceived EOF via `fuse_short_read()`.
  - Buffered writes either go through iomap buffered write (`writeback_cache`) or explicit page gathering and `FUSE_WRITE`; writeback then drains via queued background writepage requests.
  - Direct IO supports async submission if negotiated (`fc->async_dio`) but falls back to blocking for extending writes; it also coordinates with cached IO via `fuse_dio_lock()` and `FUSE_I_CACHE_IO_MODE`.
  - Misc server offloads include `FUSE_FALLOCATE`, `FUSE_COPY_FILE_RANGE{,_64}`, `FUSE_LSEEK`, `FUSE_POLL`, `FUSE_{GET,SET}LK`.
- Risks:
  - There are many cache-coherency modes: write-through, writeback cache, direct IO, passthrough, DAX. The invalidation/locking rules differ, and bugs here tend to be silent stale-data or size/mtime drift.
  - `fuse_direct_IO()` and async completion split a single VFS IO into multiple FUSE requests; partial completions use the “minimal non-negative pos” rule, which is subtle.
  - Writeback paths depend on `fi->writectr`, `FUSE_NOWRITE`, and background request limits; deadlock avoidance comments are important, especially around reclaim and mmap dirtying.
- Study notes:
  - Read the file in layers: open/release first, then cached read/write, then direct IO, then writeback, then misc ops.
  - `fuse_write_update_attr()` is the central post-write attr/version hook used by several paths.
  - `FOPEN_DIRECT_IO` explicitly overrides passthrough in multiple dispatch points.
