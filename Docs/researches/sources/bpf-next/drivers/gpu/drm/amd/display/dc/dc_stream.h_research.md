# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stream.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stream.h`
- Purpose: main public stream-state API and structure definition for mode timing, infoframes, VRR/PSR-related settings, writeback, cursor state, and update flows.
- Important symbols/config: `struct dc_stream_state`, `struct dc_stream_status`, `struct dc_stream_update`, scratch-space update pipeline (`dc_update_planes_and_stream_*`), writeback/DSC helpers, cursor APIs, dynamic metadata APIs, and many info packet fields (`vrr_infopacket`, `avi_infopacket`, etc.).
- Dependencies/integration/risk: includes `dc_types.h` and `grph_object_defs.h`; this is the central object linking sink/link/timing/plane composition to commit-time programming. Risks are update complexity and many optional pointer fields in `dc_stream_update`, which make partial-update correctness entirely caller-driven.
