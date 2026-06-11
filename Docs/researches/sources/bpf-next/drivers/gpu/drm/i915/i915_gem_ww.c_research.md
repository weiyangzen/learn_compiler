# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem_ww.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_ww.c`
Purpose and integration: wound-wait lock context utilities for multi-object GEM locking.

Important symbols/config: `i915_gem_ww_ctx_init()` initializes `ww_acquire_ctx`, object list, interruptibility, and `contended`; `i915_gem_ww_ctx_backoff()` unlocks all, slow-locks the contended reservation object, and re-adds it; `i915_gem_ww_unlock_single()` releases one locked object; `i915_gem_ww_ctx_fini()` unlocks all and finalizes the acquire context.

Risks and study notes: correctness depends on the discipline that locked objects are linked on `ww->obj_list` with held refs. `contended` ownership transfer is explicit: on failed slow-lock it drops the saved object ref itself. This is infrastructure used by GGTT pin and eviction paths.
