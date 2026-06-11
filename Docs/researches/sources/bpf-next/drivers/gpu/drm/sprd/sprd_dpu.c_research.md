# Research: sources/bpf-next/drivers/gpu/drm/sprd/sprd_dpu.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dpu.c`
Purpose: Unisoc display controller implementation providing planes, CRTC, register programming, interrupt handling, and component binding. Important symbols are the register map/bit definitions, format/rotation/blend translation helpers, `sprd_dpu_layer()`, flip/run/stop sequencing, and the ISR-backed waitqueue flow; dependencies are DMA GEM objects, OF graph/component helpers, videomode conversion, and the DSI encoder side, and the integration role is the KMS engine that feeds DPI/eDPI output. Risks/study notes: wait helpers can mark the DPU stopped even after timeout, several callers ignore timeout return values, and hardware layer selection is tied directly to immutable `zpos`.
