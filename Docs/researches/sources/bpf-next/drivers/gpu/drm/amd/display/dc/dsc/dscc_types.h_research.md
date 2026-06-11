# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dscc_types.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dscc_types.h`
Purpose: small shared type layer for DSC parameter computation. Important symbols: `NUM_BUF_RANGES`, `struct dsc_pps_rc_range`, `struct dsc_parameters`, forward-declared `struct rc_params`, and `dscc_compute_dsc_parameters()`. Dependencies/integration: wraps `struct drm_dsc_config` and adds AMD-specific derived outputs (`bytes_per_pixel`, `rc_buffer_model_size`) used by register programming. Study note: this file marks the boundary between abstract PPS math and hardware register materialization.
