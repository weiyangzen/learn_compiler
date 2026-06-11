# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb_cm.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb_cm.c`
Purpose: color-management implementation for DWB, covering OGAM LUT programming, gamut remap, and HDR multiplier. Key symbols: `dwb3_get_reg_field_ogam`, `dwb3_program_ogam_luta_settings/lutb_settings`, `dwb3_get_ogam_current`, `dwb3_program_ogam_lut`, `dwb3_ogam_set_input_transfer_func`, `dwb3_program_gamut_remap`, `dwb3_set_gamut_remap`, `dwb3_program_hdr_mult`. Dependencies/integration: uses shared CM helpers, fixed-point matrix conversion, `dc_transfer_func`, and the DWB register map; called from DWB enable/update paths. Risks/study notes: OGAM uses RAM A/B ping-pong based on current mode; LUT allocation uses `kzalloc_obj`; there is a typoed field name `exp_resion_start_segment` in helper population but only as a member assignment, so verify the struct spelling in included CM headers when tracing.
