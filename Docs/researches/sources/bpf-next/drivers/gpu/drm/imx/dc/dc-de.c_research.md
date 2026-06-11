# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-de.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-de.c`
- Purpose: component driver for Display Engine instances, including top-level polarity control and runtime-resume initialization of framegen/tcon children.
- Important symbols: `POLARITYCTRL`, `POLEN_HIGH`, `dc_de_bind()`, `dc_de_post_bind()`, `dc_de_runtime_resume()`.
- Dependencies: regmap, platform IRQ lookup, PM runtime, `dc_fg_init()` and `dc_tc_init()`.
- Integration role: owns DE-level IRQs and serves as the anchor for associated FG and TC blocks that are linked in post-bind.
- Risks: child pointers are filled later by `dc_de_post_bind()`, so ordering assumptions are deferred rather than eliminated; the runtime-resume path assumes `de->fg` and `de->tc` are ready.
- Study notes: the comment explicitly calls out component-bind ordering concerns and the post-bind workaround.
