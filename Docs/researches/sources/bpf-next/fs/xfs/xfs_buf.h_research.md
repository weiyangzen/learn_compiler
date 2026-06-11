# Research: sources/bpf-next/fs/xfs/xfs_buf.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf.h`
- Purpose: type/flag definitions and public internal API for XFS buffers and buffer targets.
- Important symbols: buffer flags (`XBF_*`, `_XBF_*`), `struct xfs_buftarg`, `struct xfs_buf_map`, `struct xfs_buf_ops`, `struct xfs_buf`, inline helpers like `xfs_buf_incore`, `xfs_buf_get`, `xfs_buf_read`, `xfs_buf_relse`, `xfs_buf_oneshot`, `xfs_buf_ispinned`, checksum helpers, buftarg APIs.
- Dependencies: Linux block, DAX, list-lru, lockref, semaphore, waitqueue, `kvec`/memory helpers.
- Integration role: central contract for all metadata buffer users, verifiers, delayed-write lists, and buftarg owners.
- Risks: API users must honor ownership rules around locks and references, especially after async submit; some flags are internal-only vs call-argument-only, and misuse would corrupt state assumptions.
- Study notes: the structure layout comments matter: first cacheline is optimized for cache-hit lookup/lock paths; `b_rhash_key == XFS_BUF_DADDR_NULL` is the uncached-buffer discriminator throughout the implementation.
