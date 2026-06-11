# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_driver.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_driver.h`
- Purpose: declarations for the high-level display driver lifecycle and access-control API.
- Important symbols/configuration: probe/remove/register/suspend/resume entry points; internal resume helper `__intel_display_driver_resume()`; access gating functions.
- Dependencies: forward declarations only.
- Integration role: interface between top-level driver code and the display orchestration layer in `intel_display_driver.c`.
- Risks: the staged API implies required call ordering, but the header itself does not encode it.
- Study notes: pair with the `.c` file comments; they document the intended sequencing much more clearly than the prototypes.
