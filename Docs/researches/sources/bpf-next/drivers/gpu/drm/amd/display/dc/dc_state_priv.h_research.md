# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_state_priv.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_state_priv.h`
- Purpose: private state helpers for SubVP/phantom stream management and stream lookup.
- Important symbols/config: `dc_state_get_stream_from_id`, `dc_state_get_pipe_subvp_type`, pairing helpers, phantom create/add/remove/release APIs, and cursor/SubVP limit helpers such as `dc_state_set_stream_subvp_cursor_limit`.
- Dependencies/integration/risk: depends on `dc_state.h` and `dc_stream.h`; it extends core state management with advanced resource virtualization. Risk is high because phantom/main stream pairing and cursor-limit flags create non-obvious invariants outside the public state API.
