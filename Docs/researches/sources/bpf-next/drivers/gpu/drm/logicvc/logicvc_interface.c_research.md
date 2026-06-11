# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_interface.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_interface.c`
Purpose: implements the encoder/connector side of LogiCVC, including panel/bridge discovery, encoder/connector type selection from DT config, power-on video enable, and optional native connector support. Important symbols are `logicvc_interface_init`, `logicvc_interface_attach_crtc`, the encoder helper callbacks, and the interface-type mapping helpers. Risks/study notes: `drm_panel_prepare()` / `drm_panel_enable()` return values are ignored, and native-connector mode enumeration is explicitly unimplemented except for panel-backed paths.
