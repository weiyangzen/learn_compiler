# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_drm.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_drm.h`
Purpose: shared driver-wide types and configuration enums for LogiCVC. Key symbols are the display interface/colorspace enums, `struct logicvc_drm_config`, `struct logicvc_drm_caps`, and `struct logicvc_drm`, which aggregates regmap, clocks, layers, CRTC, and interface state. Integration role: this header is the central object model passed through every other LogiCVC source file.
