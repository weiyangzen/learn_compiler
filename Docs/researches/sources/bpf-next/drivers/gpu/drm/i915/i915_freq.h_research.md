# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_freq.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_freq.h`
Purpose and integration: prototypes for the legacy frequency decoding helpers.

Important symbols/config: exports `i9xx_fsb_freq()`, `ilk_fsb_freq()`, and `ilk_mem_freq()`.

Risks and study notes: this header is simple; consumers need to know which generation-specific helper applies.
