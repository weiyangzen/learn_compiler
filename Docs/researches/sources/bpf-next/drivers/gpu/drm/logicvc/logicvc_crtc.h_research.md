# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_crtc.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_crtc.h`
Purpose: small declaration header for the LogiCVC CRTC wrapper. Key symbol is `struct logicvc_crtc`, which extends `drm_crtc` with a cached pending vblank event pointer, and the two exported functions `logicvc_crtc_vblank_handler()` and `logicvc_crtc_init()`. Integration role: this is the narrow interface consumed by the core driver and interface/layer attach paths.
