# Research: sources/bpf-next/drivers/gpu/drm/drm_gem.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gem.c`
- Purpose: core DRM GEM implementation for object lifetime, userspace handle/name management, fake mmap offsets, shmem-backed page acquisition, generic mmap/vmap helpers, reservation locking, and GEM LRU support.
- Important symbols/configuration: `drm_gem_init()`, `drm_gem_object_init()`, `drm_gem_private_object_init()`, handle path (`drm_gem_handle_create[_tail]()`, `drm_gem_handle_delete()`), mmap path (`drm_gem_create_mmap_offset[_size]()`, `drm_gem_mmap_obj()`, `drm_gem_mmap()`), page helpers (`drm_gem_get_pages()`, `drm_gem_put_pages()`), sync helpers (`drm_gem_dma_resv_wait()`, `drm_gem_lock_reservations()`), and LRU helpers (`drm_gem_lru_*`). `CONFIG_TRANSPARENT_HUGEPAGE` adds `drm_gem_huge_mnt_create()` for a dedicated huge tmpfs mount.
- Dependencies: Linux shmem/tmpfs, `dma_resv`, `dma-buf`, DRM VMA offset manager, `idr`, folio APIs, `vm_area_struct`, and driver-provided `drm_gem_object_funcs`.
- Integration role: this is the common substrate most GEM backends use. Helpers here are called by DMA/shmem/TTM/VRAM helpers, by framebuffer helpers for handle lookup, and by driver ioctls for open/flink/close/change-handle.
- Risks: heavy lock/refcount coupling around `object_name_lock`, `table_lock`, VMA permissions, and dma-buf export cycles; incorrect handle or mmap offset teardown can leak references or expose stale mappings. Page helpers assume page-aligned sizes and shmem-backed objects; misuse on private-only objects is explicitly invalid.
- Study notes: pay attention to the two reference domains: object refcount vs handle count. `drm_gem_mmap_obj()` takes an extra object ref for VMA lifetime. The LRU scan path temporarily moves entries to a side LRU to reduce contention while shrink callbacks run unlocked.
