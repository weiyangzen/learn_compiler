# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp.h`
- Purpose: public local API for the display controller layer.
- Important symbols: max dimensions and DMA addressing limit, `enum zynqmp_dpsub_layer_id`, enable/disable/clock/layer format/update/probe/remove APIs.
- Dependencies: forward declarations for DRM format/plane state and subsystem structs.
- Integration role: shared API between DP bridge code, KMS code, and subsystem probe logic.
- Risks: max width/height values are policy constants exposed here.
- Study notes: `ZYNQMP_DISP_MAX_DMA_BIT` documents a 44-bit DPDMA addressing constraint used at probe time.
