# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx.c`
Purpose: selects GFX RAS helper ops by GC IP version and exposes TA subblock translation. Important symbols: `ras_gfx_hw_init`, `ras_gfx_get_ta_subblock`, `ras_gfx_get_ip_funcs`; depends on `gfx_ras_func_v9_0` and `config->gfx_ip_version`; integration role is narrow: PSP TA error injection asks GFX to translate user-visible subblock IDs into TA-specific indices; risk: `ras_gfx_get_ta_subblock` assumes `gfx->ip_func` is valid after init.
