# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_deps.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_deps.h`
- Purpose: public type/API for dependency collection.
- Important symbols: `struct i915_deps` fields (`single`, `fences`, `num_deps`, `fences_size`, `gfp`) and add/sync/init/fini declarations.
- Dependencies/integration: shared with migration or reservation-walking callers.
- Risks: caller must always `fini()` after successful `init()`.
- Study notes: design favors small collections efficiently.
