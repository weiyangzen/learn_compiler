# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_stream_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_stream_encoder.c`
Purpose: full DCN3 stream-encoder implementation for HDMI/DP packet programming, DSC PPS delivery, audio setup, and stream-attribute programming. Important symbols: `enc3_update_hdmi_info_packet` and the HDMI/DP packet update/stop wrappers manage generic packet slots; `enc3_dp_set_dsc_config` and `enc3_dp_set_dsc_pps_info_packet` program DSC mode and PPS secondary data; `enc3_stream_encoder_{dvi,hdmi}_set_stream_attribute`, audio helpers, and `dcn30_dio_stream_encoder_construct` populate the runtime behavior table `dcn30_str_enc_funcs`. Dependencies/integration: heavily reuses DCN1/DCN2 helpers (`enc1_*`, `enc2_*`), AFMT/VPG subblocks, BIOS encoder-control callbacks, and DP/HDMI register helper macros; this file is the protocol-formatting layer above the link encoder. Risks/study notes: the DP info-packet function contains a duplicated `if (info_frame->vsc.valid)` block programming packet index `1` twice, which looks like copy/paste debt; many behaviors depend on `avoid_vbios_exec_table`, so testing both BIOS-driven and direct-register paths matters.
