# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-cf.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-cf.c`
- Purpose: component driver for ConstFrame blocks used as background sources on content/safety streams.
- Important symbols: register definitions for `STATICCONTROL`, `FRAMEDIMENSIONS`, `CONSTANTCOLOR`; APIs `dc_cf_get_link_id()`, `dc_cf_framedimensions()`, `dc_cf_constantcolor_*()`, `dc_cf_init()`.
- Dependencies: regmap MMIO, component framework, `dc_subdev_get_id()`, link IDs from `dc-pe.h`.
- Integration role: creates per-instance `dc_cf` objects and assigns them into content/safety slots used later by CRTC/PE logic.
- Risks: instance identification is hardcoded by physical register start address; only a small writable/readable register subset is exposed through regmap policy.
- Study notes: safety stream constant color is later used as a blue fallback frame, while content stream can provide black background.
