# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.c`
- Purpose: frontbuffer tracking/refcount glue between GEM objects and the display frontbuffer invalidation/flush infrastructure.
- Important symbols: `i915_gem_object_frontbuffer_get()` lazily allocates or reuses a per-object `i915_frontbuffer`; `frontbuffer_active()`/`frontbuffer_retire()` hook `i915_active` lifetime to flush-on-retire; `frontbuffer_release()` clears scanout/frontbuffer state and frees via RCU; exported display interface is `i915_display_frontbuffer_interface`.
- Dependencies/configuration: depends on `intel_frontbuffer` display API, `i915_active`, `frontbuffer_lock`, `i915_ggtt_clear_scanout()`, and object display flush helpers.
- Integration role: allows display code to attach frontbuffer state to GEM BOs, receive invalidate/flush callbacks, and keep display scanout synchronization tied to object/request activity.
- Risks/study notes: lifetime is shared across RCU, kref, and `i915_active`; the lazy-install race is handled under `frontbuffer_lock`. Study how retire-time flush differs from explicit `flush_for_display`.
