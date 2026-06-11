# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_limits.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_limits.h`
- Purpose: central enum definitions and hard limits for display pipes, transcoders, planes, ports, HPD pins, AUX channels, and color blocks.
- Important symbols/configuration: fixed-order `enum pipe` and `enum transcoder` with explicit comments about 1:1 mapping assumptions; `enum plane_id` and `I915_MAX_PLANES`; port aliases for Type-C/XE_LPD layouts; HPD and AUX channel enums.
- Dependencies: none besides standard preprocessing.
- Integration role: foundational numeric contract used by iteration macros, register macros, array sizing, and platform capability tables across the display driver.
- Risks: comments explicitly warn that enum values are ABI-like within the driver. Changing ordering or aliasing would break register/addressing logic and array indexing assumptions.
- Study notes: this file is small but essential. Read it before any file that uses `BIT(pipe)`, `BIT(transcoder)`, plane arrays, or port masks.
