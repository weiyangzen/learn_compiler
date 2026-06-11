# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_pages.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_pages.c`
Core GEM page lifecycle helpers: attaches/detaches `sg_table` backing, maintains page iterators, CPU mappings, panic scanout access, and per-object pin counts. Key symbols are `__i915_gem_object_set_pages()`, `__i915_gem_object_unset_pages()`, `i915_gem_object_pin_map()`, `__i915_gem_object_page_iter_get_sg()`, and the panic helpers; they compute supported page sizes from runtime GPU page-size capabilities, manage shrinker visibility, flush CPU caches, and invalidate GT TLBs. Dependencies include scatter-gather helpers, cache flush APIs, GT/TLB invalidation, framebuffer panic plumbing, and object locking/assert macros; this file is the common backend-neutral layer used by shmem, stolen, phys, TTM, and userptr objects. Main risks are subtle lock/refcount ordering (`pages_pin_count`, shrink pins), mixed WB/WC mapping rules on DGFX/LMEM, and iterator radix-tree correctness under concurrent access.
