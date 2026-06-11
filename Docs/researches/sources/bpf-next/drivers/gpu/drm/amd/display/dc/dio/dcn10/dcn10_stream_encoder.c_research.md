# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_stream_encoder.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_stream_encoder.c`
- Purpose: Core DCN10 stream encoder for HDMI/DP/DVI stream attributes, generic/info packets, blank/unblank, audio transport, and DP MSA programming.
- Important symbols: `enc1_update_generic_info_packet()` writes AFMT generic packet memory. `enc1_stream_encoder_dp_set_stream_attribute()` computes DP MSA timing/colorimetry state. `enc1_stream_encoder_hdmi_set_stream_attribute()` configures HDMI deep color/scrambling. Audio helpers include `get_audio_clock_info()`, `enc1_se_*` routines, and fixed clock tables. `dcn10_str_enc_funcs` exposes all callbacks.
- Dependencies/integration: Depends on BIOS encoder control, AFMT block, DP/HDMI packet registers, `link_service` trace callbacks, `dcn30_afmt.h`, and audio type definitions.
- Risks/study notes: This file contains a lot of encoded protocol knowledge and magic constants. Packet programming and audio clock regeneration are sensitive to exact register semantics. Several paths share `DP_SEC_CNTL`/AFMT state, so packet/audio interactions are important to audit.
