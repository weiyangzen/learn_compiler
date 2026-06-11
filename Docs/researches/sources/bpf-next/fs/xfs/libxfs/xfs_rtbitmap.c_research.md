# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtbitmap.c

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtbitmap.c`
- Purpose: implements realtime bitmap/summary buffer verification, cached block access, free-space scans, bitmap/summary mutations, realtime extent freeing, free-extent queries, and bitmap/summary file initialization.
- Important symbols: `xfs_rtbuf_verify*`, `xfs_rtbitmap_read_buf`, `xfs_rtsummary_read_buf`, `xfs_rtfind_back`, `xfs_rtfind_forw`, `xfs_rtmodify_range`, `xfs_rtmodify_summary`, `xfs_rtfree_range`, `xfs_rtfree_extent`, `xfs_rtalloc_query_range`, `xfs_rtbitmap_blockcount`, `xfs_rtsummary_blockcount`, `xfs_rtfile_initialize_blocks`.
- Core logic: bitmap words represent free/allocated realtime extents, while summary blocks count free extents by size class and bitmap block. Freeing an extent updates the bitmap, discovers the surrounding free-run boundaries, decrements old summary entries for split remnants, and increments the merged free-run summary.
- Dependencies: realtime inode mappings (`xfs_bmapi_read/write`), transaction buffer I/O/logging, rtgroup metadata verification, busy-extent tracking, superblock free-extent accounting, optional RT feature gating via `CONFIG_XFS_RT`.
- Integration role: this is the low-level allocator metadata engine for realtime space. Refcount/rmap code interact with rtgroups elsewhere, but this file owns the bitmap/summary on-disk state and geometry math.
- Risks: dual-format handling for legacy realtime vs rtgroups changes header size, endianness, and checksum rules; bit/word/block boundary arithmetic is dense and off-by-one sensitive; many paths return `-ENOSYS` or `-EINVAL` when RT/zoned configurations do not support an operation.
- Study notes: follow `xfs_rtbuf_get` to see buffer caching, then `xfs_rtmodify_range` and `xfs_rtfree_range` for actual metadata updates; the forward/backward scan helpers are the core primitives reused everywhere.
