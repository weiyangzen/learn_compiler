# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_ade.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_ade.c`
- Purpose: ADE-based CRTC/plane implementation for Kirin/Hi6220, covering power, clocks, mode setup, overlay routing, DMA scanout, clipping, and vblank IRQ.
- Important symbols/config: `ade_driver_data` exports the driver profile used by the master driver; only primary-plane path is implemented (`ADE_CH_NUM` says one channel used here); mode fixup rounds the pixel clock through `clk_round_rate()`.
- Dependencies: clocks/reset/regmap/syscon, DRM DMA framebuffer helpers, ADE register header, Kirin driver-private types.
- Integration role: hardware-specific display-controller backend plugged into the generic Kirin DRM master via `kirin_drm_data`.
- Risks/study notes: scaling/ctrans for overlay planes are TODOs; `config_max_height` bug is elsewhere but this file advertises 2048x2048 capability; several power-up callers ignore errors; debug dumping is compiled in with `ADE_DEBUG 1`.
