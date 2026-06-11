# Research: sources/bpf-next/fs/netfs/buffered_read.c

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/buffered_read.c`
- Purpose: high-level buffered read path for network filesystems, handling pagecache/readahead reads with optional cache participation and fallback to server reads or zero-fill.
- Important symbols:
  - Readahead shaping: `netfs_cache_expand_readahead()`, `netfs_rreq_expand()`.
  - Cache setup: `netfs_begin_cache_read()`, `netfs_cache_prepare_read()`, `netfs_read_cache_to_pagecache()`.
  - Iterator/buffer prep: `netfs_prepare_read_iterator()`, rolling buffer usage via `rolling_buffer_*`.
  - Main engines: `netfs_read_to_pagecache()`, `netfs_readahead()`, `netfs_read_folio()`, `netfs_read_gaps()`.
  - Buffered entry points: `netfs_buffered_read_iter()`, `netfs_file_read_iter()`.
  - Deprecated write-assist path still present: `netfs_write_begin()`, plus `netfs_prefetch_for_write()`.
- Dependencies/integration:
  - Depends on `netfs_io_request`/`subrequest` infrastructure, per-inode netfs context, FS-Cache read operations, rolling buffer logic, and filesystem-provided `netfs_ops` (`expand_readahead`, `prepare_read`, `issue_read`).
  - Integrates with MM readahead, folio/pagecache APIs, and generic `filemap_read()`.
- Risks:
  - Source selection is stateful and error-prone: cache/server/zero-fill paths all converge through the same subrequest queueing and collector logic.
  - Partial folio handling for streaming writes (`netfs_read_gaps`) is delicate: it fabricates mixed bio_vecs with a temporary sink folio.
  - Several paths drop/keep refs manually on cancellation; mispairing would leak or prematurely free subrequests.
- Study notes:
  - The core pattern is: allocate request, optionally let cache/netfs reshape it, slice into subrequests, prepare iterators, queue/issue, then collector completes.
  - `zero_point` is an important semantic boundary for avoiding server reads past known data extent.
