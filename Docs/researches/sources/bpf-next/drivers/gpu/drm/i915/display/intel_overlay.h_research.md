# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_overlay.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_overlay.h`
- Purpose: exported overlay API.
- Important symbols: setup/cleanup/availability/reset, switch-off, image and attribute IOCTL handlers.
- Dependencies/integration: used by DRM ioctl plumbing and display init/teardown.
- Risks/study notes: slim wrapper; overlay remains optional via `intel_overlay_available()`.
