# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_clock_gating.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_clock_gating.h`
- Purpose: minimal header exposing clock-gating hook setup and execution entrypoints.
- Important symbols: `intel_clock_gating_init()` and `intel_clock_gating_hooks_init()`.
- Dependencies/configuration: opaque `struct drm_device`; implementation is entirely in the `.c` file.
- Integration role: separates hook selection from later initialization call sites.
- Risks: none in the header itself; correctness depends on calling `hooks_init` before `init`.
- Study notes: use this header as the public surface for the otherwise platform-private clock-gating logic.
