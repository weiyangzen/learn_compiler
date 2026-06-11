# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.c`
Purpose: core DCN3.0 Display Writeback control path for frame capture enable/disable/update and basic output formatting. Key symbols: `dwb3_get_caps`, `dwb3_config_fc`, `dwb3_enable/disable/update`, `dwb3_is_enabled`, `dwb3_set_fc_enable`, `dwb3_set_stereo`, `dwb3_set_new_content`, `dwb3_set_denorm`, plus `dcn30_dwbc_construct`. Dependencies/integration: uses `dc_dwb_params`, register helper macros, and color-processing helpers implemented in `dcn30_dwb_cm.c`; integrates as the `dwbc_funcs` backend for DWB blocks. Risks/study notes: register locking is conditional and stateful via `DWB_UPDATE_LOCK`; `dwb3_enable` hardcodes first-pixel delay to 96; capability reporting advertises no OCSC support but does advertise OGAM/WBSCL/stereo.
