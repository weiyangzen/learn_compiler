# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_rdma.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_rdma.c`
- Purpose: display RDMA block driver that fetches framebuffer memory into the display pipeline, with IRQ-driven vblank notification and FIFO threshold configuration.
- Important symbols/config: `struct mtk_disp_rdma_data` mainly carries `fifo_size` and supported formats; `mtk_rdma_config()` programs size and underflow threshold; `rdma_fmt_convert()` maps DRM formats to HW `MEM_MODE_INPUT_FORMAT_*` values and swap bits.
- Dependencies/integration: uses DRM plane state for the single fetch layer, CMDQ/MMIO helpers, and optional DT property `mediatek,rdma-fifo-size` to override built-in FIFO size.
- Risks: only one layer is supported (`mtk_rdma_layer_nr() == 1`); visible code only handles packed RGB/YUV formats; YUV enables a fixed BT.601-to-RGB matrix, so there is no visible colorspace selection beyond `UYVY`/`YUYV`.
- Study notes: `mtk_rdma_layer_config()` is the key data path: memory format setup, optional YUV matrix enable, start address/pitch programming, GMC setting, then forcing memory mode in `GLOBAL_CON`.
