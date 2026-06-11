# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp_v13_0.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp_v13_0.c`
Purpose: PSP v13 implementation for reading/writing the RAS ring write pointer. Important symbols: `ras_psp_v13_0_ring_wptr_get`, `ras_psp_v13_0_ring_wptr_set`, `ras_psp_v13_0`; depends on SOC15 MP0 register access; integration role is the hardware-specific piece needed by `send_psp_cmd`; risk/study note: behavior is intentionally tiny, so most PSP complexity is version-independent and lives in `ras_psp.c`.
