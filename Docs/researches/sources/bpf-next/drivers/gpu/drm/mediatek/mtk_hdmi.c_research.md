# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi.c`
Purpose: MediaTek HDMI v1 bridge/audio driver handling legacy HDMI IP register programming, infoframes, audio packet/NCTS setup, HPD via CEC, and DRM bridge callbacks. Important symbols: low-level `mtk_hdmi_hw_*` helpers, audio path functions (`mtk_hdmi_aud_set_input`, `mtk_hdmi_aud_output_config`), mode programming `mtk_hdmi_output_set_display_mode()`, bridge funcs, and HDMI codec ops. Dependencies: common state from `mtk_hdmi_common.*`, CEC helper callbacks, regmap-backed register access, PHY/clocks, EDID helpers, and HDMI codec framework. Integration role: one SoC-family-specific frontend over the shared HDMI common probe path, with per-compatible constraints in `mtk_hdmi_conf_*`. Risks/study notes: bridge enable powers PHY/clocks again after `mtk_hdmi_output_set_display_mode()` already toggles PHY; audio configuration only accepts a subset of sample rates; DVI-vs-HDMI mode is inferred from EDID audio detection; secure-register writability differs based on `tz_disabled`.
