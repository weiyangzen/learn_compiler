# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_gvt_api.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gvt_api.c`
Tiny exported ABI surface for GVT consumers to query display MMIO offsets and pipe validity from an `intel_display`. Important symbols: exported namespace functions for pipe/transcoder/cursor offsets, display MMIO base, and `intel_display_device_pipe_valid()`. Integration role: wraps internal macros into stable exported helpers; risk is low, but the behavior is entirely tied to runtime display-info masks/macros.
