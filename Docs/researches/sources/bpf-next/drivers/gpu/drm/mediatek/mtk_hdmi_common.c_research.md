# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_common.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_common.c`
Purpose: shared library for MediaTek HDMI variants covering audio parameter validation, N/CTS calculation, generic bridge mode helpers, DT parsing, CEC/DDC discovery, and common probe/bridge registration. Important symbols: HDMI ACR helpers (`hdmi_recommended_n`, `mtk_hdmi_get_ncts()`), `mtk_hdmi_audio_params()`, `mtk_hdmi_dt_parse_pdata()`, and `mtk_hdmi_common_probe()`. Dependencies: DRM EDID/bridge helpers, HDMI codec framework, syscon/regmap, OF graph/i2c lookup, and a version config table passed from variant drivers. Integration role: centralizes common state initialization so v1 and v2 drivers mainly supply bridge/audio ops and clock name tables. Risks/study notes: `of_clk_get_by_name()` clocks are acquired manually rather than devm-managed here; CEC absence is tolerated only as `-EOPNOTSUPP`; audio codec platform data hardcodes `max_i2s_channels = 2` even though other code supports multichannel layouts.
