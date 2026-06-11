# Research: sources/bpf-next/drivers/gpu/drm/stm/drv.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/drv.c`
- Purpose: top-level STM32 DRM platform driver that allocates the DRM device, initializes mode_config, delegates hardware setup to LTDC, and wires suspend/resume.
- Important symbols: `drv_driver` (`DRIVER_MODESET | DRIVER_GEM | DRIVER_ATOMIC`), custom dumb-buffer allocator `stm_gem_dma_dumb_create()` with 128-byte pitch / 4-line height alignment, `drv_load()` / `drv_unload()`, PM callbacks, DT match table with per-SoC `ltdc_plat_data`.
- Dependencies: DRM DMA GEM/fbdev helpers, atomic helpers, runtime PM, aperture removal, and the LTDC backend defined in `ltdc.h`.
- Integration role: this is the master driver for `"st,stm32-ltdc"` compatible nodes; it creates the DRM device, invokes `ltdc_load()`, registers with DRM core, and starts a simple client with default `RGB565`.
- Risks: `dma_set_coherent_mask()` return value is ignored; runtime/system suspend stores state in `ldev->suspend_state` and assumes no double-suspend; max framebuffer size is fixed at `2048x2048` regardless of later SoC capabilities.
- Study notes: SoC differentiation is intentionally small here: only `pad_max_freq_hz` is passed in from match data, with most capability discovery deferred to LTDC register probing.
