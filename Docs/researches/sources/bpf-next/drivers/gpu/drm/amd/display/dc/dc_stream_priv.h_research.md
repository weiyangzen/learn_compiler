# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stream_priv.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stream_priv.h`
- Purpose: private stream helpers for construction/IDs and panel luminance-based flicker calculations.
- Important symbols/config: `dc_stream_construct`, `dc_stream_destruct`, `dc_stream_assign_stream_id`, and several `dc_stream_calculate_*flickerless*` helpers operating on refresh-rate/luminance constraints.
- Dependencies/integration/risk: includes `dc_stream.h`; these helpers support internal stream initialization plus panel-behavior policy. Study note: flicker logic is separated into private helpers, implying higher-level VRR/Replay code consults them indirectly.
