# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_trace.h

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_trace.h`
- Purpose: declarations for the DP trace utility API.
- Important symbols: all `dp_trace_*` prototypes plus `dp_trace_source_sequence`.
- Dependencies: `link_service.h`.
- Integration role: accessor/mutator surface for any code that wants to record or query DP trace state on a link.
- Risks/study notes: interface is intentionally granular; there is no bulk snapshot API in the visible subset.
