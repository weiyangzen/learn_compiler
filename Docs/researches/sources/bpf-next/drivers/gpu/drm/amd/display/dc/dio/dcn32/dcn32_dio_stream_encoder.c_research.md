# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.c`
Purpose: DCN3.2 stream encoder keeps the DCN314-style FIFO-based DP path and HDMI/DVI setup, but packages it with slightly different unblank logic and a smaller public API. Important symbols: `enc32_dp_set_odm_combine`, `enc32_stream_encoder_dp_unblank`, `enc32_dp_set_dsc_config`, `enc32_set_dig_input_mode`, `enc32_reset_fifo`, and `enc32_enable_fifo`; the `dcn32_str_enc_funcs` table reuses most packet/audio helpers from DCN30. Dependencies/integration: depends on DCN30 packet/audio code, AFMT/VPG, and link-service tracing; it sits between OTG timing generation and DP/HDMI transport formatting. Risks/study notes: FIFO reset waits on `DIG_SYMCLK_FE_ON` with a TODO comment, so the exact synchronization contract appears unsettled; the BIOS-bypass DVI/HDMI paths no longer explicitly reset `DIG_START`, reflecting changed hardware semantics.
