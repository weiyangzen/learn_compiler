# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb_pin.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb_pin.h`
Exports framebuffer pin/unpin helpers and `intel_fb_get_map()`. It is the narrow interface between plane setup code and the pinning implementation, with the important split between raw GGTT pinning and higher-level plane pin/unpin orchestration.
