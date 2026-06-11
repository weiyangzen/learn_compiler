# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_ttm_buddy_manager.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ttm_buddy_manager.h`
- Purpose: public wrapper types and APIs for the buddy-backed TTM manager.
- Important symbols/config: `struct i915_ttm_buddy_resource`, `to_ttm_buddy_resource()`, init/fini/reserve/visible-size/avail APIs, selftest-only visible-size override.
- Dependencies/integration: shared between the TTM manager implementation and users needing to inspect block lists or resource metadata.
- Risks/study notes: `used_visible_size` is tracked in pages, while other size inputs are often bytes; unit discipline matters.
