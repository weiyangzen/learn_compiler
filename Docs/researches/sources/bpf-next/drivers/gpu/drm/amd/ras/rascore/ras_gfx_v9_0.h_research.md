# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.h`
Purpose: enumerates all exposed GFX9 subblocks and exports the v9.0 ops table. Important symbols: `enum ras_gfx_v9_subblock`, `gfx_ras_func_v9_0`; integration role is shared index space between callers and the mapping table implementation; study note: enum ordering is effectively part of the injection ABI because `.c` indexes directly into the array by enum value.
