# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_quirks.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_quirks.c`
- Purpose: DMI-based machine quirks for AMD DM.
- Important symbols/config: `struct amdgpu_dm_quirks`, static `quirk_entries`, callback-driven `dmi_quirk_table`, and `retrieve_dmi_info()` that maps matched quirks onto `amdgpu_display_manager`.
- Dependencies/integration: Uses Linux DMI matching and sets DM flags consumed elsewhere, notably `aux_hpd_discon_quirk` used by MST AUX transfer and `edp0_on_dp1_quirk`.
- Risks/study notes: Global `quirk_entries` is process-wide mutable state, not per-device; table is fixed and comment already calls out need for a more dynamic mechanism; callbacks only ever set bits, so repeated probing is monotonic.
