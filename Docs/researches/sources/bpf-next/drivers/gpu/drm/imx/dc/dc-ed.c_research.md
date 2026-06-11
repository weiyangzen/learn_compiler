# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-ed.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-ed.c`
- Purpose: component driver for External Destination blocks, including pixel-engine config and stream source selection.
- Important symbols: PEC/config regmaps, `dc_ed_pec_src_sel()`, `dc_ed_pec_sync_trigger()`, `dc_ed_init()`, bind/probe/remove functions.
- Dependencies: regmap, component framework, link IDs from `dc-pe.h`, `dc_subdev_get_id()`.
- Integration role: terminates content/safety streams and is the point where CRTC/plane code switches output between constframe and layerblend inputs.
- Risks: `dc_ed_pec_src_sel()` silently ignores invalid sources except for failure to find a matching ID; regmap access tables expose different readable/writable/volatile subsets.
- Study notes: init places the block in external kick mode with gamma apply disabled and power enabled.
