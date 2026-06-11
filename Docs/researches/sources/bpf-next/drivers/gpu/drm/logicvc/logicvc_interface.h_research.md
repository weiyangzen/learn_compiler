# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_interface.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_interface.h`
Purpose: declarations for the LogiCVC display interface wrapper. Key symbol is `struct logicvc_interface`, which owns a DRM encoder, DRM connector, and optional panel/bridge pointers; exported functions are `logicvc_interface_init()` and `logicvc_interface_attach_crtc()`. Integration role: this header defines the bridge between the core `logicvc_drm` object and external display endpoints.
