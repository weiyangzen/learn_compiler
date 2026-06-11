# Research: sources/bpf-next/fs/nfs/direct.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/direct.c`
- Purpose: uncached/direct I/O path for NFS reads, writes, and swap I/O. It bypasses page-cache data caching while still coordinating completion, commit, and inode size/state updates.
- Important symbols: `struct nfs_direct_req`, `nfs_file_direct_read()`, `nfs_file_direct_write()`, `nfs_swap_rw()`, `nfs_direct_wait()`, `nfs_direct_complete()`, `nfs_direct_write_completion()`, `nfs_direct_commit_complete()`, `nfs_init_directcache()/nfs_destroy_directcache()`.
- Request lifecycle: `nfs_direct_req_alloc()` allocates a slab-backed request with `kref`, completion, work item, commit-info, and lock/open contexts. Async completions decrement `io_count`; final completion signals the caller and releases resources.
- Read path: `nfs_direct_read_schedule_iovec()` pins user pages via `iov_iter_get_pages_alloc2()`, builds `nfs_page` requests, submits them via `nfs_pageio_init_read()`, and read completion accounts bytes, marks pages dirty for user-backed iterators when needed, and updates delegated atime.
- Write path: `nfs_direct_write_schedule_iovec()` builds `nfs_page` writes and submits them with conditional stability. Completion may require follow-on commit (`NFS_ODIRECT_DO_COMMIT`) or rescheduling (`NFS_ODIRECT_RESCHED_WRITES`), handled by workqueue-driven state transitions.
- Integration role: called from `file.c` for `IOCB_DIRECT` and swap operations; it also hooks into pNFS commit plumbing via `nfs_commit_info`, `pnfs_*_commit_info`, and `nfs_pageio` completion ops.
- Dependencies: NFS page/request APIs, inode direct-I/O begin/end accounting, writeback/commit helpers, workqueues (`nfsiod_workqueue`), lock contexts, fscache invalidation, and generic VFS sync helpers.
- Risks/study notes: the tricky parts are partial/truncated I/O accounting (`max_count`, `count`, `error`), refcounting between `kref` and `io_count`, and write retry/commit state transitions. Good entry points are `nfs_file_direct_write()` and the `nfs_direct_write_completion() -> queue_work() -> nfs_direct_write_schedule_work()` chain.
