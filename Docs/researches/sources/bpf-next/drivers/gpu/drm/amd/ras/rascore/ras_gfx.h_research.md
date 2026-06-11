# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx.h`
Purpose: small interface layer for GFX-specific RAS helpers. Important symbols: `struct ras_gfx_ip_func`, `struct ras_gfx`, `ras_gfx_get_ta_subblock`; integration role is versioned dispatch state stored inside `ras_core_context`; study note: this module exists solely to abstract TA error-injection subblock mapping.
