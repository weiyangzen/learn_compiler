# Research: sources/bpf-next/fs/netfs/direct_read.c

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/direct_read.c`
- Purpose: unbuffered/direct read path that bypasses pagecache and local cache, slicing requests to transport limits and supporting synchronous or async completion.
- Important symbols:
  - Iterator shaping: `netfs_prepare_dio_read_iterator()`.
  - Dispatch loop: `netfs_dispatch_unbuffered_reads()`.
  - Core execution: `netfs_unbuffered_read()`.
  - Public entry points: `netfs_unbuffered_read_iter_locked()`, `netfs_unbuffered_read_iter()`.
- Dependencies/integration:
  - Uses the same `netfs_io_request` / subrequest / collector framework as buffered reads, but sources are always `NETFS_DOWNLOAD_FROM_SERVER`.
  - Integrates with `inode_dio_begin/end`, `kiocb_write_and_wait`, `file_accessed`, and iterator extraction/pinning for async user-backed I/O.
  - Relies on filesystem `netfs_ops->issue_read` and optional `prepare_read`.
- Risks:
  - Async direct I/O must preserve user-backed iterator state by extracting/pinning bvec-backed iterators; mistakes here would corrupt or outlive user buffers.
  - TODO markers show bounce-buffer support is not implemented in the visible code, so special transformations are not handled here.
  - Submission/completion ordering still relies on `ALL_QUEUED`, pause, and failure bits; same concurrency hazards as buffered read collector paths apply.
- Study notes:
  - The direct path mostly reuses netfs request machinery, differing primarily in iterator ownership and lack of pagecache/cache-source logic.
