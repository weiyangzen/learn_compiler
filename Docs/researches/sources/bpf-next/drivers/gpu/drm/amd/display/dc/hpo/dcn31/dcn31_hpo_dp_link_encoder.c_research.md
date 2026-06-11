# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.c`
- Purpose: implements DCN3.1 HPO DP link encoder control for 128b/132b DP2 link bring-up, training/test patterns, MST allocation, link PHY state reporting, and BIOS transmitter programming.
- Important symbols: `dcn31_hpo_dp_link_enc_enable/disable`; `dcn31_hpo_dp_link_enc_set_link_test_pattern` with extensive `DP_TEST_PATTERN_*` handling; `dcn31_hpo_dp_link_enc_update_stream_allocation_table` programs up to 4 VC rows then triggers `SAT_UPDATE`; `dcn31_hpo_dp_link_enc_set_throttled_vcp_size` converts fixed-point slots to `X/Y`; `dcn31_hpo_dp_link_enc_enable_dp_output` and `set_ffe` call VBIOS `transmitter_control`.
- Dependencies: register access via `reg_helper.h`, BIOS interface via `dc_bios`, fixed-point helpers, stream allocation structs, and link encoder base types.
- Integration role: hardware-facing implementation behind `struct hpo_dp_link_encoder_funcs` for DCN31-class HPO DP links.
- Risks/study notes: lane encoding only distinguishes 1, 2, and “else 4” lanes; `REG_WAIT` timing comments document expected HW latency and are useful for bring-up; failures in BIOS control paths only log and `BREAK_TO_DEBUGGER()`.
