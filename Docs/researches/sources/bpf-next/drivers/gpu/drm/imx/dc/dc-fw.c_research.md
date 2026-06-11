# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fw.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fw.c`
- Purpose: FetchWarp fetch-unit component specialization.
- Important symbols: PEC/config regmap definitions, `dc_fw_set_fmt()`, `dc_fw_set_framedimensions()`, `dc_fw_init()`, `dc_fw_bind()`.
- Dependencies: common fetch-unit helpers, component/regmap framework, DRM format info.
- Integration role: provides the second display fetch unit (`FetchWarp2`) that can feed layerblend as a secondary input source.
- Risks: PEC regmap only exposes `PIXENGCFG_DYNAMIC`; any missing init beyond writing `LINK_ID_NONE` must come from common helpers.
- Study notes: unlike FetchLayer, this unit explicitly programs top-level `CONTROL` input/raster mode fields during format setup.
