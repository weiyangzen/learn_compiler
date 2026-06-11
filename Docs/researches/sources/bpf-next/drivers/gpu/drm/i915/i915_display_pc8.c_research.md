# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_display_pc8.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_display_pc8.c`
- Purpose: implements display-parent PC8 block/unblock hooks using forcewake.
- Important symbols: `i915_display_pc8_block()`, `i915_display_pc8_unblock()`, `i915_display_pc8_interface`.
- Dependencies/integration: display parent interface and uncore forcewake API.
- Risks: forcewake-based PC8 prevention is blunt; mismatched block/unblock calls would affect power behavior.
- Study notes: intentionally tiny policy shim.
