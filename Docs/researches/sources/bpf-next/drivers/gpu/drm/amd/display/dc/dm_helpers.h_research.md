# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_helpers.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_helpers.h`
- Purpose/integration: large DM-to-DC helper API surface covering GPU memory, EDID parsing, DP MST management, DPCD/AUX/I2C access, clock programming, panel settings, DMUB sync calls, and misc OS/display-manager hooks.
- Key symbols/deps: numerous exported functions such as `dm_helpers_dp_read_dpcd`, `dm_helpers_dp_mst_*`, `dm_set_dcn_clocks`, `dm_helper_dmub_aux_transfer_sync`, `dm_helpers_get_sbios_edid`, plus shared enums/opaque structs from `dc_types.h`, `dc.h`, and DMUB/AUX types.
- Risks/study notes: this is a major integration seam, not an implementation; any behavior inference must come from definitions elsewhere, but the function list shows DC’s dependencies on OS services, MST manager state, and firmware messaging.
