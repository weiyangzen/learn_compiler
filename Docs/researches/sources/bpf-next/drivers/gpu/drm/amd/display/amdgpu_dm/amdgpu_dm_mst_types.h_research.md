# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.h

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.h`
- Purpose: Public MST/DSC interface for the AMD DM layer.
- Important symbols/config: Branch/vendor constants (`DP_BRANCH_DEVICE_ID_90CC24`, Synaptics vendor-space offsets/macros), FEC overhead multipliers, `enum mst_msg_ready_type`, and `struct dsc_mst_fairness_vars`.
- Dependencies/integration: Declares entry points consumed by other DM code for connector init, fake MST encoders, sideband event handling, MST DSC computation, pre-validation, and per-port mode support checks.
- Risks/study notes: Header exposes vendor-specific detection macros that assume byte layout in DPCD vendor data; fairness state struct is intentionally small, so most DSC context remains implicit in caller-owned stream/connector state.
