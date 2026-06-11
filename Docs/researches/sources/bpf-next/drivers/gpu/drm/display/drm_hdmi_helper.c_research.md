# Research: sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_helper.c`
- Purpose: HDMI protocol helpers for HDR DRM infoframes, AVI infoframe color/content metadata, TMDS character-rate computation, and ACR N/CTS lookup/calculation.
- Important symbols: `drm_hdmi_infoframe_set_hdr_metadata()`, `drm_hdmi_avi_infoframe_colorimetry()`, `drm_hdmi_avi_infoframe_bars()`, `drm_hdmi_avi_infoframe_content_type()`, `drm_hdmi_compute_mode_clock()`, `drm_hdmi_acr_get_n_cts()`.
- Dependencies/integration: uses connector state properties (`hdr_output_metadata`, `colorspace`, TV margins, content type), EDID-derived sink HDR metadata, CEA mode matching, and HDMI infoframe structures/helpers from the DRM/HDMI stack.
- Configuration/data: `hdmi_colorimetry_val[]` maps DRM colorspace enums to HDMI AVI colorimetry bits. `hdmi_acr_n_cts[]` is the fixed TMDS-rate table used before fallback CTS calculation.
- Risks: HDR helper logs unsupported sink EOTF but still fills the frame. Colorimetry helper only handles normal/extended colorimetry fields; ACE formats are explicitly left as TODO. `drm_hdmi_compute_mode_clock()` rejects invalid deep-color cases such as VIC 1 with non-8bpc or YCbCr422 above 12 bpc.
- Study notes: `drm_hdmi_compute_mode_clock()` normalizes YCbCr422 to 8 bpc for clock purposes and halves clock for YCbCr420 before applying double-clock and deep-color scaling. `drm_hdmi_acr_get_n_cts()` prefers table values for exact/common TMDS rates, otherwise uses the spec’s recommended `N = 128 * Fs / 1000` and computes CTS from the character rate.
