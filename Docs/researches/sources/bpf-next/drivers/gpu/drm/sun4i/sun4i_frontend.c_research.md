# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_frontend.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_frontend.c`
- Purpose: Allwinner display frontend/scaler/colorspace block implementation, used when backend alone cannot handle format conversion or scaling.
- Important symbols: scaler coefficient tables, exported BT.601 YUV->RGB coefficients `sunxi_bt601_yuv2rgb_coef`, runtime PM entry points `sun4i_frontend_init/exit`, format support and translation helpers, and update routines for buffer/format/coordinates.
- Dependencies: component framework, runtime PM, clk/reset/regmap, DRM framebuffer/DMA/format helpers, local driver state from `sun4i_drv.h`.
- Integration role: optional pipeline component registered in `drv->frontend_list`; backends can acquire it and use it for one layer requiring tiling/YUV/scaling conversion before feeding backend RGB formats.
- Risks: format support is tightly enumerated; unsupported sequences return `-EINVAL`. Runtime resume enables clocks and resets without checking clock API return values. Some behavior is implicitly tied to backend assumptions, such as only RGB output formats being supported.
- Study notes: tiled modifier handling is explicit and hardware-specific (`DRM_FORMAT_MOD_ALLWINNER_TILED`). Runtime PM is the power-control boundary; exported `sun4i_frontend_init()`/`exit()` are just PM get/put wrappers.
