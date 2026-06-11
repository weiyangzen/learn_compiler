# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_regs.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_regs.h`
Purpose: register/bitfield definitions for the LogiCVC controller, including timing registers, control bits, interrupt bits, power control, IP version parsing, per-layer registers, and layout limits. Important symbols are `LOGICVC_CTRL_*`, `LOGICVC_INT_*`, `LOGICVC_POWER_CTRL_*`, `LOGICVC_LAYER_*`, and helper macros like `LOGICVC_BUFFER_SEL_VALUE()`. Integration role: hardware programming code in the CRTC/layer/interface/core files relies on this as its MMIO ABI map.
