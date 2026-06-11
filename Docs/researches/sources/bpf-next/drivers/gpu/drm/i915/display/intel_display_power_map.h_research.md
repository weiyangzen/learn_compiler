# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_map.h

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_map.h`
- Purpose: minimal declaration header for the power-domain-to-power-well map initializer/cleanup.
- Important symbols: `intel_display_power_map_init()` and `intel_display_power_map_cleanup()`.
- Dependencies: only forward declaration of `struct i915_power_domains`.
- Integration role: separates the platform mapping construction logic from the higher-level domain manager in `intel_display_power.c`.
- Risks: none in this file itself; it is a thin API boundary.
- Study notes: useful mainly to locate where `power_domains->power_wells` is populated and freed.
