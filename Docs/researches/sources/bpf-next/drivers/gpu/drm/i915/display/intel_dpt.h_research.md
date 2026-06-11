# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpt.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpt.h`
Small header exporting the DPT control surface for CRTC setup and system PM. It depends only on forward declarations of `intel_crtc` and `intel_display`; study it alongside framebuffer code that decides when DPT is used, since this header itself carries no policy.
