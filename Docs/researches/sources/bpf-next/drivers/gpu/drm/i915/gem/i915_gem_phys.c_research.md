# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_phys.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_phys.c`
Implements a legacy “phys” backend by converting shmem-backed objects into one DMA-coherent physically contiguous allocation and copying contents in/out page-by-page. Important functions are `i915_gem_object_get_pages_phys()`, `i915_gem_object_put_pages_phys()`, `i915_gem_object_pwrite_phys()`, `i915_gem_object_pread_phys()`, and `i915_gem_object_attach_phys()`; attach rejects tiled/swizzled/busy/purgeable objects and permanently pins the physical pages. It depends on shmem pagecache access, DMA coherent allocation, chipset flushes, and the generic page set/unset helpers; integration point is a shmem-to-phys transition for special objects. Risks: error path in `get_pages_phys()` returns `-ENOMEM` even after non-ENOMEM failures during page copy, and the code reuses `sg_assign_page()` with a coherent virtual address cast as `struct page *`, which is a deliberate backend trick but easy to misunderstand.
