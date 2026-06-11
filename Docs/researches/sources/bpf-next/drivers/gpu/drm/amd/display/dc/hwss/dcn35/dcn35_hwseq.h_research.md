# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.h

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.h`
- Purpose: prototype surface for DCN3.5-specific HW sequencing and power-gating/root-clock operations.
- Important symbols/configuration: exposes PG/block calculators, root clock control, DRR/static-screen/long-vblank helpers, cursor offload entry points, and updated link/idle-power functions.
- Dependencies/integration: includes `hw_sequencer_private.h`, indicating these APIs are consumed by the same function-table mechanism as earlier generations.
- Risks/study notes: duplicates the `dcn35_dsc_pg_control()` declaration, a harmless but visible header hygiene issue worth cleaning when touching this area.
