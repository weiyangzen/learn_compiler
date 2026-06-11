# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.h`
- Purpose: declarations and data structure for GGTT fence-register handling.
- Important symbols/configuration: `struct i915_fence_reg` with LRU link, `vma`, `pin_count`, `active`, dirty/tiling parameters, plus APIs to reserve/unreserve fences, restore fence state, and save/apply bit-17 swizzling.
- Dependencies: list support, `i915_active`, forward declarations for GGTT/VMA/GT/GEM object/SG table.
- Integration role: shared contract between GGTT fencing implementation and callers needing fence pinning or swizzle maintenance.
- Risks: callers must respect VM mutex and runtime PM requirements enforced in the `.c`; the header itself just exposes the state shape.
- Study notes: `dirty` is important conceptually: it tracks when software’s notion of a fence no longer matches programmed hardware.
