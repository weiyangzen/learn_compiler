# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb.c`
This is the core framebuffer-layout and modifier policy implementation for i915 display. It defines modifier descriptors, modifier-specific format overrides, CCS/aux/clear-color plane mapping, tiling geometry, stride/alignment rules, framebuffer view generation (`normal`, `rotated`, `remapped`), DPT eligibility, remap/rotation sizing, offset math, and final framebuffer object initialization/destruction/dirty handling. Integration spans DRM framebuffer creation, plane validation, DPT creation, frontbuffer flushing, and hardware scanout constraints; risks are high because many rules are generation- and modifier-specific, some views are mutually exclusive (`rotation` vs POT remap), and subtle offset/stride/alignment mistakes would corrupt scanout.
