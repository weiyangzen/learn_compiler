# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_active.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_active.h`
- Purpose: public API for `i915_active` and `i915_active_fence`.
- Important symbols: `__i915_active_fence_init()`, `i915_active_fence_set()`, `i915_active_fence_get()`, `i915_active_add_request()`, `i915_active_wait()`, `i915_active_acquire_preallocate_barrier()`, `i915_request_add_active_barriers()`, `i915_active_create()/get()/put()`, and await flag bits.
- Dependencies/integration: includes active type definitions and request API; used by resource-tracking code across GEM/GT subsystems.
- Risks: APIs expose lifetime-sensitive operations; callers must balance acquire/release and understand exclusive vs per-timeline tracking.
- Study notes: comments provide a strong conceptual model for why one fence per timeline is enough.
