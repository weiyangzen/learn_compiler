# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-lb.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-lb.c`
- Purpose: layerblend component driver and programming helpers.
- Important symbols: input-select tables, `dc_lb_pec_dynamic_prim_sel()`, `dc_lb_pec_dynamic_sec_sel()`, `dc_lb_pec_clken()`, `dc_lb_mode()`, `dc_lb_position()`, `dc_lb_init()`.
- Dependencies: regmap, component framework, DRM blend alpha constant, link IDs from `dc-pe.h`.
- Integration role: overlays constframe and fetch-unit inputs into the content stream; plane code programs it per update.
- Risks: valid primary selections depend on the layerblend instance number; bad selections only warn; blend configuration is hardcoded to one specific opaque-alpha blending formula.
- Study notes: `dc_lb_init()` starts fully neutral with both inputs `LINK_ID_NONE` and PEC clocking disabled.
