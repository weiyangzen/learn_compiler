# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.c`
- Purpose: eDP Replay capability detection, configuration, and activation helpers.
- Important symbols/config: `amdgpu_dm_link_supports_replay()` checks FreeSync, VSDB replay mode, eDP rev, ALPM, Adaptive-Sync SDP, and panel deviation caps; `amdgpu_dm_set_replay_caps()` gates on embedded signal, panel policy, and DMUB feature capability; `amdgpu_dm_link_setup_replay()` fills replay enable options.
- Dependencies/integration: Works through `dc_link`, connector state, DMUB feature caps, and `link_srv` callbacks such as `dp_setup_replay()` and `edp_set_replay_allow_active()`.
- Risks/study notes: Replay support is policy-heavy and depends on multiple independent caps all being present; setup writes into `link->replay_settings.config` and assumes later DC/link-service consumers honor those fields; enable path rejects connectors marked `disallow_edp_enter_replay`.
