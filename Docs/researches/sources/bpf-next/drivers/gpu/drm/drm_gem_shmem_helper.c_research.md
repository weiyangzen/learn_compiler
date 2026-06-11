# Research: sources/bpf-next/drivers/gpu/drm/drm_gem_shmem_helper.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gem_shmem_helper.c`
- Purpose: GEM backend for pageable shmem-backed objects, with pinning, vmap/vunmap, sg-table creation, mmap fault handling, PRIME import, madvise/purge, and dumb-buffer creation.
- Important symbols/configuration: init/create/release/free (`drm_gem_shmem_init()`, `create()`, `release()`, `free()`), page lifecycle (`drm_gem_shmem_get_pages_locked()`, `put_pages_locked()`, `pin[_locked]()`, `unpin[_locked]()`), mapping (`vmap[_locked]()`, `vunmap[_locked]()`, `mmap()`), purge/advice (`drm_gem_shmem_madvise_locked()`, `purge_locked()`), sg-table path (`drm_gem_shmem_get_pages_sgt()`), and VM ops `drm_gem_shmem_vm_ops`.
- Dependencies: GEM core shmem object init, shmem page helpers from `drm_gem.c`, dma-buf/PRIME, `vmap`, DMA mapping APIs, x86 cache attribute changes (`set_pages_array_wc/wb`) when `CONFIG_X86`, and KUnit-only wrapper exports.
- Integration role: standard backend for simple GEM drivers using anonymous pageable memory; exposes both driver-facing sg-table access and userspace mmap faulting with PFN insertion.
- Risks: multiple refcount domains (`pages_use_count`, `pages_pin_count`, `vmap_use_count`) must stay balanced; purge destroys mmap offset and truncates shmem backing, so callers must respect `madv` state. Imported objects follow different map/unmap rules than native shmem objects.
- Study notes: native mmap pins page backing before userspace faults and uses custom fault handlers to insert PFNs, including PMD-sized mappings where supported. The helper deliberately changes shmem GFP mask away from movable memory because these pages may stay pinned for long periods.
