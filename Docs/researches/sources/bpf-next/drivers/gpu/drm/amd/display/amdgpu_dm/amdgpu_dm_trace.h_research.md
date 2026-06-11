# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_trace.h

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_trace.h`
- Purpose: Tracepoint definitions for DM/DC register access, atomic state transitions, plane state, clocks, brightness, FPU entry/exit, ISM events, and more.
- Important symbols/config: `TRACE_SYSTEM amdgpu_dm`; event classes like `amdgpu_dc_reg_template` and `amdgpu_dm_plane_state_template`; concrete events for connector/crtc/plane atomic checks, cursor updates, DC pipe state, clock states, brightness, and ISM.
- Dependencies/integration: Consumed by runtime tracing macros (`trace_amdgpu_*`, `TRACE_DCN_FPU`) across DM/DC; includes DRM object types and DC core types in the event ABI.
- Risks/study notes: Trace definitions are effectively ABI for tooling and debugging; visible issues include `disp_dpp_voltage_level_khz` being printed but not assigned in `amdgpu_dm_dc_clocks_state`, and `vready_offset` being assigned from `vupdate_offset` in `dcn_optc_lock_unlock_state`, both of which can skew diagnostics.
