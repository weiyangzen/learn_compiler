# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_disp.c`
- Purpose: implements the ZynqMP display controller half of the subsystem: AV buffer manager, blender, layer format tables, DMA setup, live-vs-memory input handling, and display controller probe/remove.
- Important symbols: `struct zynqmp_disp_format` and large static format tables (`avbuf_vid_fmts`, `avbuf_gfx_fmts`, `avbuf_live_fmts`); AVBUF helpers configure format, clocks, channels, audio/video enable; blender helpers manage output format, CSC, background color, and global alpha; layer helpers manage format selection, DMA descriptors, enable/disable, and DMA channel allocation.
- Dependencies: DRM format helpers, DMAengine/Xilinx DPDMA, media bus formats, subsystem struct `zynqmp_dpsub`, register definitions in `zynqmp_disp_regs.h`.
- Integration role: owns memory/live input formatting and DMA programming underneath both the DRM KMS path and the live-input bridge path.
- Risks: live and non-live modes are assumed globally per subsystem, with explicit “hybrid mode not supported”; `zynqmp_disp_layer_update()` derives stride gaps directly from framebuffer pitches and no clipping/scaling exists; format tables and CSC matrices are hardcoded; `dmaengine_slave_config()` return value is ignored.
- Study notes: useful anchor points are `zynqmp_disp_create_layers()` for capability setup and `zynqmp_disp_layer_update()` for per-frame DMA programming. Only non-live DPDMA input and DP output are implemented in this visible file.
