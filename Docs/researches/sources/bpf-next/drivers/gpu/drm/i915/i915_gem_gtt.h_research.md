# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem_gtt.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_gtt.h`
Purpose and integration: declarations and flag definitions for GTT page preparation and node placement.

Important symbols/config: `I915_COLOR_UNEVICTABLE` marks non-VMA nodes in `drm_mm`; exported functions are `prepare_pages`, `finish_pages`, `reserve`, and `insert`; pin/bind flags define search/eviction constraints plus bind scope (`PIN_GLOBAL`, `PIN_USER`) and fixed-offset handling.

Risks and study notes: these flags are reused broadly; understanding them is necessary to read GGTT pinning, VMA placement, and eviction behavior in the other files.
