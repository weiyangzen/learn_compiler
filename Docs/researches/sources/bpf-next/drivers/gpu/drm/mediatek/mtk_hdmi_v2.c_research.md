# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_v2.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_v2.c`
Purpose: MediaTek HDMI v2 bridge/audio driver with runtime PM, threaded HPD/PORD IRQ handling, DRM HDMI state-helper integration, modern infoframe ops, and richer audio formatting. Important symbols: power/clock control (`mtk_hdmi_v2_enable/disable`), HPD state machine and ISR thread, infoframe write/clear callbacks, audio setup path `mtk_hdmi_v2_aud_output_config()`, YUV420 downsampling, and debugfs ABIST control. Dependencies: common HDMI probe/state from `mtk_hdmi_common.*`, DRM HDMI/SCDC helpers, regmap, PHY configure/power APIs, runtime PM, and v2 DDC child device. Integration role: variant-specific driver for MT8188/MT8195 that plugs bridge funcs and codec ops into the common core and exposes HDMI bridge operations like `hdmi_write_avi_infoframe`. Risks/study notes: HPD state distinguishes cable-only vs powered sink; bridge attach briefly powers hardware to prime IRQ/debounce state; ABIST only supports a hardcoded subset of resolutions; audio startup/hw_params do little validation beyond delegating to common code.
