# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.c

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.c`
- Purpose/integration: DCN42 stream encoder specialization; reuses DCN401 DP path but replaces HDMI/audio/info-packet handling to use APG-based audio and slightly different register layout.
- Key symbols/deps: custom HDMI attribute setup/reset, DP info-packet stop, DSC PPS packet emission, DP/HDMI audio setup/enable/disable, `enc42_se_enable_audio_clock()`, and constructor `dcn42_dio_stream_encoder_construct()`; depends on APG (`dcn31_apg.h`), VPG packet writes, DCN401 helpers, and legacy `enc1/enc3/enc35` shared routines.
- Risks/study notes: audio master/secondary packet sharing is explicit here (`DP_SEC_CNTL`, `DIG_FE_AUDIO_CNTL`), so packet disable order matters; compare with DCN401 when chasing HDMI infoframe or DP audio regressions because field locations changed (`HDMI_AUDIO_INFO_LINE` now in CONTROL0).
