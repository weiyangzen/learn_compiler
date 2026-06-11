# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gfxpll.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_gfxpll.c`
Purpose: implementation of the shared GFX PLL object used for display controller, GMC, and GPU clock reporting. Important symbols are the register bitfield union, `loongson_gfxpll_get_rates`, `loongson_gfxpll_print`, `loongson_gfxpll_init`, and `loongson_gfxpll_create()`. Risk/study notes: `loongson_gfxpll_update()` is a stub (`TODO`), so this file is currently read-mostly/inspection-oriented rather than a full clock-control implementation.
