# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_layer.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_layer.h`
Purpose: public layer/plane types and helpers for LogiCVC. Key symbols are `struct logicvc_layer_config`, `struct logicvc_layer_formats`, `struct logicvc_layer`, and `struct logicvc_layer_buffer_setup`, plus lookup/init helpers used by the rest of the driver. Integration role: this header defines the plane-side state machine that `logicvc_crtc.c`, `logicvc_mode.c`, and the core driver depend on.
