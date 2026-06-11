# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_stream_encoder.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_stream_encoder.c`
- Purpose: DCN20 stream encoder extension adding newer HDMI packet control layout, DSC/PPS support, dynamic metadata transport, SDP line-number control, ODM combine, and refined DP unblank behavior.
- Important symbols: `enc2_update_hdmi_info_packet()` matches DCN20 packet control register layout. `enc2_update_gsp7_128_info_packet()` writes 128-byte PPS data across AFMT generic slots 7-10. `enc2_dp_set_dsc_config()` and `enc2_dp_set_dsc_pps_info_packet()` configure DSC transport. `enc2_set_dynamic_metadata()` routes DP/HDMI/Dolby Vision metadata. `enc2_stream_encoder_dp_unblank()` changes FIFO reset ordering versus DCN10. `dcn20_str_enc_funcs` overrides only the generation-specific pieces.
- Dependencies/integration: Reuses many DCN10 helpers directly; adds DSC, metadata, and packet-line fields from the larger `dcn10_stream_encoder` register struct.
- Risks/study notes: DSC PPS programming spans multiple generic packet banks and depends on exact packet indices and line ordering. Dynamic metadata and regular SDP/audio all share stream-enable state, so enable sequencing is a likely regression surface.
