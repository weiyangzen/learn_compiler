# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen_hdmi.c

Source group: `group-001778-3dc1fd22f48b`
Grouped report: `Docs/researches/groups/group-001778-3dc1fd22f48b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen_hdmi.c`
- Purpose: HDMI/DP audio-video programming for DCE4-era Evergreen display blocks. It configures ACR/DTO timing, infoframes, speaker allocation, SAD/ELD-derived audio descriptors, mute/deep-color state, and secondary stream enablement.
- Important symbols/configuration: `dce4_audio_enable()` toggles global/pin audio bits in `AZ_HOT_PLUG_CONTROL`. `evergreen_hdmi_update_acr()` writes 32/44.1/48 kHz CTS/N pairs and switches between HW/SW CTS depending on bits-per-component. `dce4_hdmi_audio_set_dto()` and `dce4_dp_audio_set_dto()` program DCCG DTO phase/module and source selection, with a DCE4.1 DP refclock divider adjustment.
- HDMI/DP integration path: `evergreen_hdmi_enable()` enables AVI/audio infoframes and AFMT sample sending only when the attached connector reports `display_info.has_audio`. `evergreen_dp_enable()` enables AFMT audio packets plus DP secondary stream packets (`ASP/ATP/AIP`) and sets `N_BASE_MULTIPLE` from DP link clock for non-DCE6 hardware.
- Descriptor/infoframe programming: `evergreen_hdmi_write_sad_regs()` maps CEA SAD formats into codec endpoint descriptor registers and folds stereo PCM frequencies. `evergreen_set_avi_packet()` writes AVI infoframe payload bytes into AFMT registers. `dce4_set_audio_packet()`, `dce4_set_vbi_packet()`, and `dce4_set_mute()` control recurring packet emission and AVMUTE.
- Dependencies: DRM connector/mode state (`drm_connector`, `drm_display_mode`, EDID/latency fields), Radeon encoder/CRTC wrappers (`to_radeon_encoder`, `to_radeon_crtc`, connector lookup helpers), register access macros (`RREG32`, `WREG32`, `WREG32_ENDPOINT`), and audio clock helpers such as `radeon_audio_decode_dfs_div`.
- Risks: this code directly maps EDID/connector capabilities into hardware registers with little abstraction; wrong offsets or stale connector state would surface as silent audio failures. Several code paths branch on ASIC generation (`ASIC_IS_DCE41`, `ASIC_IS_DCE6`) and DP clock assumptions, so family-specific regressions are likely if extended.
- Study notes: the file is organized by function rather than pipeline stage. A useful reading order is DTO setup, SAD/speaker programming, packet setup, then final `*_enable()` toggles.
