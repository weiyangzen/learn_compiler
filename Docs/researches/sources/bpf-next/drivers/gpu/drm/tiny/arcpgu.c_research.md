# Research: sources/bpf-next/drivers/gpu/drm/tiny/arcpgu.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/arcpgu.c`
- Purpose: DRM tiny driver for Synopsys ARC PGU display hardware using `drm_simple_display_pipe`; programs timing, pixel format, DMA scanout address, and optional bridge/virtual connector hookup.
- Important symbols/config: `struct arcpgu_drm_private` owns `drm_device`, MMIO regs, `clk`, simple pipe, and fallback virtual connector. Register macros (`ARCPGU_REG_*`) and control bits define the HW ABI. Supported scanout formats are `RGB565`, `XRGB8888`, `ARGB8888`; default preferred mode is `640x480`, but `mode_config.max_*` is capped at `1920x1080`.
- Dependencies: DRM atomic/simple-kms helpers, GEM DMA framebuffer helpers, OF graph bridge discovery, reserved memory/DMA setup, and Linux clock framework. `arc_pgu_update()` depends on DMA GEM objects via `drm_fb_dma_get_gem_obj()`.
- Integration role: `arcpgu_load()` wires the device into DRM, discovers either an external bridge from DT or a simulated virtual connector, initializes mode config, and registers fbdev client with default `RGB565`. Probe/remove follow standard `devm_drm_dev_alloc` + `drm_dev_register` lifecycle.
- Risks/study notes: `arc_pgu_set_pxl_fmt()` linearly scans formats and does not `break`; safe here but slightly sloppy. `mode_config.max_*` and connector mode limits differ (`1920x1080` vs no-EDID modes up to `8192x8192`), so validity is split across layers. Clock setting happens after timing register programming and return value from `clk_set_rate()` is ignored. `ARGB8888` is treated like XRGB at HW control level, so alpha is scanout-only, not blended.
