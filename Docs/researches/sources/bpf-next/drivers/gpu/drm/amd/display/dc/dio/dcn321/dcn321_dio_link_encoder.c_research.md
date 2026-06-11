# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn321/dcn321_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn321/dcn321_dio_link_encoder.c`
Purpose: DCN3.21 link encoder is a light constructor/vtable variant on top of DCN32 behavior. Important symbols: `dcn321_link_enc_funcs` points to `enc32_hw_init`, `dcn32_link_encoder_enable_dp_output`, and `dcn31_link_encoder_set_dio_phy_mux`, while `dcn321_link_encoder_construct` sets `DP_IS_USB_C` from connector ID and imports connector-speed capability bits. Dependencies/integration: uses DCN31/32 helpers instead of redefining behavior, so it mainly captures platform capability policy. Risks/study notes: its vtable still uses older `dcn20_link_encoder_is_in_alt_mode` and `dcn20_link_encoder_get_max_link_cap`, unlike DCN32/DCN401; that visible asymmetry is important when tracing USB-C handling across generations.
