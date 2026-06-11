# Research: sources/bpf-next/fs/ntfs/malloc.h

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/malloc.h`
- Purpose: tiny NTFS-specific memory-allocation wrapper layer choosing `kmalloc` vs `__vmalloc` and exposing NOFS helpers.
- Important symbols: `__ntfs_malloc()`, `ntfs_malloc_nofs()`, `ntfs_malloc_nofs_nofail()`, `ntfs_free()`.
- Dependencies: slab/vmalloc/highmem kernel allocators.
- Integration role: convenience API for filesystem code that wants page-rounded allocations under `GFP_NOFS`, avoiding reclaim recursion into filesystem paths.
- Risks: small allocations are rounded up to a full page, so waste is intentional. Large allocations only proceed if requested pages are below `totalram_pages()`, which is a simple guard rather than a strong availability check. `ntfs_malloc_nofs_nofail()` can sleep indefinitely.
- Study notes: `ntfs_free()` uses `kvfree()`, so callers can free either kmalloc- or vmalloc-backed buffers transparently.
