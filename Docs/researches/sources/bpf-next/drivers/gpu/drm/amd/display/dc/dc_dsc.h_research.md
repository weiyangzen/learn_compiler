# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dsc.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dsc.h`
- Purpose: public DSC helper API for parsing sink DSC caps and computing encoder/bandwidth/config decisions.
- Important symbols/config: `struct dc_dsc_bw_range`, `struct display_stream_compressor`, `struct dc_dsc_policy`, `struct dc_dsc_config_options`; key entry points are `dc_dsc_parse_dsc_dpcd`, `dc_dsc_compute_bandwidth_range`, `dc_dsc_compute_config`, and policy toggles like `dc_dsc_policy_set_max_target_bpp_limit`.
- Dependencies/integration/risk: includes `dc_types.h`, so it operates on core DC timing and decoded DSC caps (`struct dsc_dec_dpcd_caps`). Integration is between DPCD capability parsing and link/timing validation. Risk is policy/config split being acknowledged as temporary in comments, so DM-owned overrides can obscure hardware-vs-policy boundaries.
