# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_hdmi_types.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_hdmi_types.h`
- Purpose: HDMI/dual-mode adaptor/SCDC register and bitfield definitions used by DC.
- Important symbols/config: adaptor constants like `DP_ADAPTOR_TYPE2_*`, `DP_HDMI_DONGLE_ADDRESS`, SCDC register offsets like `HDMI_SCDC_TMDS_CONFIG`, and raw byte decoders such as `union hdmi_scdc_update_read_data`, `union hdmi_scdc_ced_data`, `union hdmi_scdc_manufacturer_OUI_data`.
- Dependencies/integration/risk: depends only on `os_types.h`, then gets included through `dc_types.h`; it supports dongle detection and HDMI 2.0 SCDC status/control handling. Risk is the same bitfield/raw-layout sensitivity seen in DP types.
