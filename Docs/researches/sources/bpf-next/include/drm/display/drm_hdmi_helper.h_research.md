# Research: sources/bpf-next/include/drm/display/drm_hdmi_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_hdmi_helper.h`
- Purpose: generic HDMI infoframe, mode clock, and ACR computation helpers for DRM connectors/encoders.
- Important symbols: AVI infoframe population helpers for colorimetry/bars/content type, HDR metadata packing, `drm_hdmi_compute_mode_clock()` for TMDS-character-rate style calculations, and `drm_hdmi_acr_get_n_cts()` for audio clock regeneration parameters.
- Dependencies/integration: depends on Linux HDMI infoframe structs plus DRM connector state, display mode, and output color format enums.
- Risks: helper results are sensitive to connector state fields such as colorspace and HDR metadata; callers must ensure those states were validated first. Clock computation must match transport mode (bpc/color format) exactly.
- Study notes: this header is about derived metadata/timing math, not link bring-up. It is likely used during atomic check/enable phases.
