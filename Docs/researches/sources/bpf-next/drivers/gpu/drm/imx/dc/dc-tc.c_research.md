# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-tc.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-tc.c`
- Purpose: timing-controller component driver and initialization of output bit mapping.
- Important symbols: `TCON_CTRL`, `MAPBIT*` registers, `dc_tc_mapbit[]`, `dc_tc_init()`, `dc_tc_bind()`.
- Dependencies: regmap, component framework, `dc_subdev_get_id()`.
- Integration role: final output-side block after frame generation; initialized on DE runtime resume.
- Risks: the hardcoded bit mapping assumes pixels reaching TCON are 30-bit BGR and the next bridge expects 30-bit RGB.
- Study notes: init resets TCON to bypass-like POR default then bulk-writes eight map registers.
