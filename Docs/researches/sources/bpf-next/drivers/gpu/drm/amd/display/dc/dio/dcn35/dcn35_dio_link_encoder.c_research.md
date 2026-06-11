# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_link_encoder.c`
Purpose: DCN3.5 link encoder adds split FE/BE-style enable semantics, unified-link-assignment branching, foreground clock-gating control, and explicit DPIA enable/disable helpers. Important symbols: `dcn35_is_dig_enabled`, `dcn35_get_dig_mode`, and `dcn35_link_encoder_setup` program/check `DIG_BE_CLK_CNTL`; `dcn35_link_encoder_set_fgcg` toggles `DIO_FGCG_REP_DIS`; `dcn35_link_encoder_enable_dp_output`, `_enable_dp_mst_output`, and `_disable_output` choose between DCN31 USB4/DPIA logic and older direct logic based on `unify_link_enc_assignment`; `dcn35_link_encoder_enable_dpia_output` and `_disable_dpia_output` package DMUB DPIA commands. Dependencies/integration: builds on DCN31 alt-mode/max-link-cap logic, DMUB command transport, and connector-speed BIOS capabilities. Risks/study notes: behavior depends on a config flag rather than only hardware generation, so the same binary may exercise materially different control paths; `link_dpia_control` assumes DMUB command success without visible error handling.
