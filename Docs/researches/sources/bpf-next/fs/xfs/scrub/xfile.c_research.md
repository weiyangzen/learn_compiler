# Research: sources/bpf-next/fs/xfs/scrub/xfile.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfile.c`
- Purpose: implements `xfile`, a tmpfs/shmem-backed temporary storage object for online scrub/repair code that needs large, pageable, indexed memory without exposing it to userspace.
- Important symbols: `xfile_create`/`xfile_destroy` manage an unlinked shmem file; `xfile_load`/`xfile_store` do page-cache-based memcpy I/O and normalize short/error cases to `-ENOMEM`; `xfile_get_folio`/`xfile_put_folio` expose locked folios for in-place access; `xfile_seek_data` and `xfile_discard` support sparse scanning and cache truncation.
- Configuration/details: uses `shmem_kernel_file_setup`, `VMA_NORESERVE`, `mapping_set_gfp_mask(..., GFP_KERNEL)` to avoid highmem backing, and a private `lock_class_key` so lockdep treats xfiles separately from normal inodes.
- Dependencies: Linux shmem/folio/pagecache APIs, `memalloc_nofs_save`, XFS tracepoints, and callers that provide their own concurrency control.
- Integration role: scratch storage layer for scrub helpers like `xfarray`; effectively a swappable staging buffer that behaves like memory but is backed by tmpfs page cache.
- Risks: no internal locking; partial progress is collapsed to `-ENOMEM`, which is convenient for callers but loses precise fault cause; `xfile_get_folio` assumes requested ranges do not span a folio; dirtying folios to pin them in cache is subtle and easy to misuse.
- Study notes: the key design choice is “treat a shmem file like pageable RAM”; read the size-extension path before `SGP_CACHE` allocations and the writeback-error checks to understand failure handling.
