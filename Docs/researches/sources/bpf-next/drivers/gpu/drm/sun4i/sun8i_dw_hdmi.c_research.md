# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.c`
Purpose: wrapper around Synopsys `dw_hdmi` for newer Allwinner SoCs, handling reset/regulator/clock/PHY bring-up, possible-CRTC discovery, TMDS clock rate updates, and SoC-specific mode limits. Important symbols are `sun8i_dw_hdmi_bind()`, `sun8i_dw_hdmi_find_possible_crtcs()`, the `mode_valid_*()` quirk callbacks, and the `sun8i_dw_hdmi_quirks` table.
Dependencies/integration: bridges DRM encoder state into `dw_hdmi_bind()` and uses an external Allwinner HDMI PHY component plus optional TCON TOP graph traversal. Risks/study notes: `drm_simple_encoder_init()` is called without visible error handling, multi-CRTC discovery depends on DT graph correctness, and the H6 path enables `use_drm_infoframe` while older paths rely more on PHY-side quirks.
