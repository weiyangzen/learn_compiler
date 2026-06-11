# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lvds.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lvds.h`
Purpose: LVDS API and non-I915 stubs. Important API: port-enabled query, init, encoder lookup, dual-link query. Integration role: isolates older LVDS support from callers. Study note: `intel_get_lvds_encoder()` and `intel_is_dual_link_lvds()` are convenience helpers for other display code.
