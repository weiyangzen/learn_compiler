# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.c`
- Purpose: Core DCN10 link encoder implementation for DVI/HDMI/DP/DP-MST, PHY training patterns, MST allocation, HPD/AUX setup, and VBIOS transmitter control.
- Important symbols: `dcn10_lnk_enc_funcs` exposes the full encoder API. Key routines include `dcn10_link_encoder_construct()` (feature detection and preferred-engine setup), `dcn10_link_encoder_hw_init()` (VBIOS init + AUX/HPD init), `dcn10_link_encoder_enable_{tmds,dp,dp_mst}_output()`, `dcn10_link_encoder_disable_output()`, `dcn10_link_encoder_dp_set_lane_settings()`, `dcn10_link_encoder_dp_set_phy_pattern()`, and `dcn10_link_encoder_update_mst_stream_allocation_table()`.
- Dependencies/integration: Heavily tied to `dc_bios` command tables, `link_encoder`/`stream_encoder` abstractions, GPIO HPD handling, DP/HDMI timing structures, and large register maps from `dcn10_link_encoder.h`.
- Risks/study notes: This file mixes policy, VBIOS calls, and direct register programming. Many behaviors are table- or magic-value-driven (DIG mode numbers, pattern symbols, MST retries). Several functions rely on assertions rather than recoverable validation.
