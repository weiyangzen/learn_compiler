# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.c`
- Purpose: AMD DisplayPort MST glue for DRM connector/encoder lifecycle, AUX transfers, EDID/sink discovery, sideband IRQ handling, and MST-specific DSC bandwidth allocation/validation.
- Important symbols/config: `dm_dp_aux_transfer()` maps DRM AUX/I2C-over-AUX to DC `dc_link_aux_transfer_raw()`, including the `aux_hpd_discon_quirk` workaround; connector hooks are `dm_dp_mst_connector_funcs` and `dm_dp_mst_connector_helper_funcs`; DSC logic is mostly gated by `CONFIG_DRM_AMD_DC_FP`; `PEAK_FACTOR_X1000`, PBN/FEC helpers, and `dsc_mst_fairness_params` drive MST DSC fairness.
- Dependencies/integration: Sits between DRM MST helpers (`drm_dp_mst_*`, atomic time slots, EDID helpers) and DC sink/link objects (`dc_link_add/remove_remote_sink`, DSC parsing/config, bandwidth queries). It also touches HDCP state restoration, FreeSync caps, debugfs, and DPCD capability probing.
- Risks/study notes: High statefulness and reference-count sensitivity around `dc_sink`, `drm_edid`, and MST port lifetime; DPCD/quirk-heavy code paths depend on specific branch vendors and topology depth; DSC fairness mutates atomic MST slot allocations iteratively and is a good place to study bandwidth/payload failures; `pre_validate_dsc()` clones `dc_state` streams and toggles `mode_changed`, so mismatched ownership or partial cloning would be fragile.
