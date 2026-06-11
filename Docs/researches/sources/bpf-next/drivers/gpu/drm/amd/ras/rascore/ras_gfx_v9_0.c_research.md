# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.c`
Purpose: large table-driven mapping for GFX9.x subblocks, including TA subblock numbers and hardware/software-supported error-type masks. Important symbols: `enum ta_gfx_v9_subblock`, `struct ras_gfx_subblock_t`, `ras_gfx_v9_0_subblocks`, `gfx_v9_0_get_ta_subblock`; depends on `enum ras_gfx_v9_subblock` from the header and TA error-type bitmasks; integration role is validation plus translation before PSP TA injection; risks: support masks are encoded positionally in macro arguments, making maintenance error-prone, and sparse/unsupported table entries fail with `-EPERM`.
