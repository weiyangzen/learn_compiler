# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_plane_priv.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_plane_priv.h`
- Purpose: private plane helpers for construction/destruction and state-to-pipe mapping.
- Important symbols/config: `dc_plane_construct`, `dc_plane_destruct`, `dc_plane_get_pipe_mask`.
- Dependencies/integration/risk: includes `dc_plane.h` and exposes internals needed by core state/resource code, not external clients. Study note: `get_pipe_mask` hints each plane may span multiple pipes after resource assignment.
