# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem_evict.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_evict.c`
Purpose and integration: address-space eviction engine for GGTT/PPGTT VMA placement. It is used when GTT reservations or inserts need space and may evict idle or active VMAs depending on flags.

Important symbols/config: `i915_gem_evict_something()` finds room for a new node using `drm_mm_scan`, LRU-ish `bound_list` traversal, optional GGTT flush/idle fallback, and eventual unbind of selected VMAs. `i915_gem_evict_for_node()` evicts anything overlapping a fixed target range with coloring awareness. `i915_gem_evict_vm()` attempts full VM eviction, with optional `busy_bo` reporting for WW retry flows. Helpers `grab_vma()`/`ungrab_vma()` stabilize objects during eviction.

Risks and study notes: eviction correctness depends on pins, activity state, cache-color guard pages, and global-vs-local VM differences. GGTT eviction may stall the GPU via `ggtt_flush()` because not all bindings are tracked uniformly through VMA activity. `PIN_NONBLOCK` significantly changes behavior; callers must expect `-ENOSPC` instead of waiting.
