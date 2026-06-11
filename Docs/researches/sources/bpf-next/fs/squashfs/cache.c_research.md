# Research: sources/bpf-next/fs/squashfs/cache.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/cache.c`
- Purpose: generic in-memory cache for decompressed metadata, fragments, and optionally datablocks.
- Important symbols: `squashfs_cache_get()/put()` implement refcounted cache lookup/fill/eviction; `squashfs_cache_init()/delete()` allocate per-entry page arrays plus page actors; `squashfs_read_metadata()` walks metadata across compressed blocks; `squashfs_read_table()` reads uncompressed table blobs.
- Dependencies: spinlocks, wait queues, page-sized heap buffers, `squashfs_read_data()`, and `squashfs_page_actor`.
- Integration role: metadata-heavy operations (`inode`, `dir`, `xattr`, fragment lookup) depend on this cache to avoid repeated decompression. `read_page` cache is reused by `file_cache.c`.
- Risks: cache fill runs unlocked, then wakeups reconcile waiters; bugs here affect sleep/wakeup correctness and cache-entry lifetime. `squashfs_read_metadata()` must keep `<block, offset>` advancement exact across block boundaries.
- Study notes: cache entries store decompressed bytes in kmalloc’d page chunks rather than vmalloc, explicitly to avoid vmalloc fragmentation concerns.
