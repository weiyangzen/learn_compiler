# Research: sources/bpf-next/drivers/gpu/drm/stm/ltdc.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/ltdc.c`
- Purpose: main LTDC display controller implementation for STM32 SoCs, covering mode setting, plane programming, interrupt/vblank/CRC handling, YCbCr conversion, and per-hardware-version capability discovery.
- Important symbols: extensive register map/macros; capability tables `ltdc_pix_fmt_*`, `ltdc_drm_fmt_*`, `ltdc_layer_regs_*`; helpers `ltdc_get_caps()`, `ltdc_plane_atomic_update()`, `ltdc_crtc_mode_set_nofb()`, `ltdc_irq*()`, and PM helpers `ltdc_suspend()` / `ltdc_resume()`.
- Dependencies: DRM atomic/plane/CRTC/bridge/panel/of helpers, DMA GEM helpers, regmap, clocks, reset, runtime PM, media bus format definitions, and platform data from `drv.c`.
- Integration role: this is the hardware-specific heart of `stm-drm`: `drv.c` allocates `struct ltdc_device`, then `ltdc_load()` discovers outputs from DT, sets up encoder/bridge links, maps registers, derives capabilities from hardware ID, registers IRQs, creates planes/CRTC, and enables runtime PM.
- Risks: hardware-version branching is dense and central; bugs here can mis-size register offsets or supported formats. Several YCbCr/logging paths use `drm_err()` even for fallback/default behavior. Plane updates cast DMA addresses to `u32`, so support is intentionally limited to 32-bit DMA addressing.
- Study notes: shadow-register behavior differs materially across generations (`plane_reg_shadow`), so flush/disable paths bifurcate. Version `0x0401xx` adds the major feature jump: flexible pixel formats, YCbCr in/out, CRC, dynamic z-order, rotation, and FIFO threshold support.
