# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_internal.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_internal.c`
- Purpose: implements “internal” private GEM objects backed by freshly allocated volatile pages rather than userspace-visible backing storage.
- Important symbols: `i915_gem_object_get_pages_internal()` allocates an `sg_table` with variable page orders and retries at smaller orders if DMA mapping fails; `i915_gem_object_put_pages_internal()` tears pages down and resets dirty/domain state; `__i915_gem_object_create_internal()` initializes the object as volatile, CPU-domain-owned, and cache coherent according to LLC presence.
- Dependencies/configuration: depends on scatterlist helpers, GTT page preparation/finish, object alloc/init helpers, and platform quirks like `IS_I965GM/I965G` forcing `DMA32`.
- Integration role: provides a backend for private driver BOs such as ring buffers or similar short-lived pinned internal allocations where persistence across reclaim is not required.
- Risks/study notes: contents are explicitly volatile and not zeroed here; callers must assume data is valid only while pinned. The fallback from large-order allocations to order-0 pages is important for reliability and fragmentation behavior.
