# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_active_types.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_active_types.h`
- Purpose: data-structure definitions backing `i915_active`.
- Important symbols: `struct i915_active_fence` and `struct i915_active` fields: `count`, `mutex`, `tree_lock`, `cache`, `tree`, `excl`, `flags`, `active/retire` callbacks, `work`, `preallocated_barriers`.
- Dependencies/integration: minimal type-only header shared by public API and implementation.
- Risks: the exposed layout is tightly coupled to implementation tricks like cached node reuse and barrier preallocation.
- Study notes: this is the smallest place to see the tracker’s state model.
