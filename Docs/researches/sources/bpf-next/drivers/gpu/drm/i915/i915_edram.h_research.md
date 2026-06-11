# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_edram.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_edram.h`
Purpose and integration: forward declaration header for eDRAM detection.

Important symbols/config: exports `void i915_edram_detect(struct drm_i915_private *i915);`.

Risks and study notes: include guard name is `__I915_DRAM_H__`, which is slightly inconsistent with filename `i915_edram.h`; functionally harmless here but worth noticing during grep-based navigation.
