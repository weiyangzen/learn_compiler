# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fl.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fl.c`
- Purpose: FetchLayer fetch-unit component specialization built on the common fetch-unit framework.
- Important symbols: register-offset macros per fraction, `dc_fl_set_fmt()`, `dc_fl_set_framedimensions()`, `dc_fl_init()`, `dc_fl_bind()`.
- Dependencies: `dc-fu.h` common ops/helpers, DRM format info, component/regmap infrastructure.
- Integration role: provides one display fetch unit (`FetchLayer0`) used by plane code to fetch DMA framebuffer data into the content stream.
- Risks: only one instance is described; pixel-format support is whatever `dc_fu_get_pixel_format_*()` exposes.
- Study notes: this specialization turns off YUV conversion and programs component bit/shift layout from DRM format metadata.
