# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object.c`
- Purpose: core GEM object implementation: allocation/init/free lifecycle, cache/PAT coherency bookkeeping, mmap cleanup, page teardown, migration capability checks, object read helpers, and free-work deferral.
- Important symbols: `i915_gem_get_pat_index()` and `i915_gem_object_has_cache_level()` implement cache-level/PAT translation; `i915_gem_object_set_cache_coherency()` and `_set_pat_index()` derive `cache_coherent`/`cache_dirty`; `i915_gem_close_object()` tears down context LUT and mmap permissions on handle close; `__i915_gem_object_pages_fini()` and `__i915_gem_free_object()` form the destruction path; `i915_gem_object_read_from_page()` abstracts page vs iomem reads; migration helpers are `i915_gem_object_{evictable,migratable,can_migrate,migrate}`.
- Dependencies/configuration: depends on DRM GEM object funcs, DMA-buf import/export, TTM region state, frontbuffer/mmap release helpers, RCU-delayed free queues, and platform checks like `IS_DGFX`, `HAS_FLAT_CCS`, `IS_JASPERLAKE`, `IS_ELKHARTLAKE`.
- Integration role: this file is the central implementation of generic GEM object behavior shared across shmem, LMEM, internal, dma-buf, and exec/mmap/display paths.
- Risks/study notes: object destruction is intentionally multi-phase and RCU/deferred because VMA unbind and mmap revoke can sleep. Cache coherency comments are dense but important; they explain why `cache_dirty` is security-relevant for userspace-visible pages and why PAT-user-controlled objects bypass normal cache-level assumptions.
