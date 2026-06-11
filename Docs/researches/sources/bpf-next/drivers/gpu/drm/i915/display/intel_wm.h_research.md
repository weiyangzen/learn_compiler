# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm.h`
- Purpose: public watermark-management API header.
- Important symbols/configuration: declares update/compute/init/sanitize/debugfs helpers and `intel_wm_plane_visible()`.
- Dependencies: forward-declares atomic/crtc/plane/display state types.
- Integration role: glue layer between higher-level display sequencing and backend watermark implementations.
- Risks: none in the header itself beyond exposing a thin abstraction whose real semantics depend on `display->funcs.wm`.
- Study notes: treat it as the service boundary; all generation-specific details are intentionally behind function pointers.
