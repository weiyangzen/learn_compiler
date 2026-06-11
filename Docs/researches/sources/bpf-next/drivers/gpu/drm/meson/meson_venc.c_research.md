# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_venc.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_venc.c`
Purpose: implements Meson VENC programming for HDMI, CVBS, and MIPI-DSI paths, plus ENCL gamma loading and global VENC reset/init. Important symbols: hard-coded mode tables (`meson_cvbs_enci_*`, many `meson_hdmi_*` presets, `meson_hdmi_venc_vic_modes[]`), helpers like `meson_venc_hdmi_supported_mode()`, `meson_venc_hdmi_venc_repeat()`, and the main register sequencers `meson_venc_hdmi_mode_set()`, `meson_venci_cvbs_mode_set()`, `meson_venc_mipi_dsi_mode_set()`, `meson_venc_init()`. Dependencies/integration: consumes `drm_display_mode`, Meson register definitions, `meson_vpp_setup_mux()`, HHI `regmap`, and updates `priv->venc` state used elsewhere. Risks/study notes: timing math is full of hardware-specific magic numbers and interlace edge cases; DMT fallback synthesizes ENCP timings instead of using a preset; gamma register polling only warns on timeout; HDMI/CVBS behavior depends heavily on VIC lookup and repeat/latency flags, so those branches are the main study path.
