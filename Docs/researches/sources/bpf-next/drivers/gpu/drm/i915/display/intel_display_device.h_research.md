# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_device.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_device.h`
- Purpose: shared type and macro definitions for display platform identification and runtime capability queries.
- Important symbols/configuration: `INTEL_DISPLAY_PLATFORMS()` bitmap-backed platform flags; `intel_display_runtime_info` and `intel_display_device_info`; many `HAS_*`/`IS_DISPLAY_VER*`/`DISPLAY_*` macros; MMIO offset helpers like `INTEL_DISPLAY_DEVICE_PIPE_OFFSET()`.
- Dependencies: bitops/types and `intel_display_limits.h`; relies on `STEP_*` values and `drm_WARN_ON()` from included users.
- Integration role: this header is the display feature policy layer. Almost all generation checks in the driver collapse to these macros rather than open-coded platform tests.
- Risks: macro-heavy API hides side effects and can duplicate logic; correctness depends on `intel_display_device.c` filling runtime info accurately; platform aliases and display-version gates can be subtle.
- Study notes: understand the distinction between immutable `DISPLAY_INFO()` flags and mutable `DISPLAY_RUNTIME_INFO()` flags; many runtime checks intentionally use the latter because fuses or straps can disable features.
