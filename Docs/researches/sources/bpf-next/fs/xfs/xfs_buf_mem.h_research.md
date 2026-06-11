# Research: sources/bpf-next/fs/xfs/xfs_buf_mem.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf_mem.h`
- Purpose: declares the in-memory buftarg API and feature-detection helpers.
- Important symbols: `XMBUF_BLOCKSIZE`, `xfs_buftarg_is_mem`, `xmbuf_alloc/free`, `xmbuf_finalize`, `xmbuf_trans_bdetach`, `xmbuf_map_backing_mem`.
- Dependencies/configuration: most API is gated by `CONFIG_XFS_MEMORY_BUFS`; without it, helpers collapse to false/no-op-style macros except `xmbuf_map_backing_mem`.
- Integration role: isolates CONFIG-dependent usage sites from shmem-backed implementation details.
