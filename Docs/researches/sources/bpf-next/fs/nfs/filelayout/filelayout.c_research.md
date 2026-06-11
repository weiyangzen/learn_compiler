# Research: sources/bpf-next/fs/nfs/filelayout/filelayout.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/filelayout/filelayout.c`
- Purpose: main pNFS NFSv4.1 file-layout driver. It registers the layout driver, decodes layout segments, selects data servers, and routes read/write/commit traffic either to DSes or back to the MDS on failures.
- Important symbols: `filelayout_type`, `filelayout_alloc_lseg()/free_lseg()`, `filelayout_decode_layout()`, `filelayout_read_pagelist()`, `filelayout_write_pagelist()`, `filelayout_commit_pagelist()`, `filelayout_pg_test()`, `filelayout_async_handle_error()`.
- Layout semantics: computes DS offsets for sparse vs dense striping, validates stripe geometry/deviceid linkage, and stores per-layout commit metadata in `struct nfs4_filelayout`.
- I/O flow: `filelayout_pg_init_*()` acquires/refreshes layouts; `filelayout_read_pagelist()` and `filelayout_write_pagelist()` choose the DS and DS filehandle, adjust offsets, then issue async RPC via DS clients with custom `rpc_call_ops`.
- Error handling: `filelayout_async_handle_error()` classifies DS/session/layout/transport failures, scheduling session recovery, delaying retries, marking deviceids/layouts unusable, or forcing resend through the MDS with `NFS_IOHDR_REDO`.
- Commit handling: unstable DS writes trigger layoutcommit/commit-list plumbing through `filelayout_commit_ops`; commit buckets depend on stripe mode and selected DS index.
- Dependencies/integration: deep coupling with pNFS core (`pnfs_*`), NFSv4.1 session sequencing, DS client discovery, layout/deviceid caches, and generic NFS pageio/commit code.
- Risks/study notes: DS failover/reset-to-MDS behavior is the core subtlety. Follow `filelayout_write_done_cb()` plus `filelayout_async_handle_error()` to understand recovery policy.
