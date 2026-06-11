# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.h

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.h`
- Purpose: Public Replay interface and mode-option bits.
- Important symbols/config: `enum replay_enable_option` exposes bitmask values for static-screen, video, general UI, and coasting modes; function prototypes cover capability checks and runtime enable/disable.
- Dependencies/integration: Shared header for DM replay orchestration.
- Risks/study notes: Prototype `amdgpu_dm_replay_enable(struct dc_stream_state *stream, bool enable)` names the second argument `enable`, while implementation uses it as `wait`; type matches, but the semantic name mismatch is a maintenance hazard.
