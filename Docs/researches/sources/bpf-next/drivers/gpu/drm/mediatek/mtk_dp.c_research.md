# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dp.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dp.c`
- Purpose: full MediaTek DP/eDP transmitter driver implementing DRM bridge, AUX channel, link training, video/audio setup, HPD handling, PHY calibration, and optional HDMI-codec audio exposure.
- Important symbols/config: `struct mtk_dp` is the central state; `struct mtk_dp_data` differentiates DP vs eDP and SoC-specific SMC/audio/efuse behavior; DT parsing requires endpoint `data-lanes` and `max-linkrate-mhz`; eFuse formats are SoC-specific arrays used to extract PHY calibration fields from NVMEM.
- Dependencies/integration: hooks into DRM bridge/connector/EDID/AUX APIs, DRM DP helpers for DPCD and training, Linux PHY, NVMEM, ARM SMC firmware calls, regmap MMIO, and optional `hdmi-codec`; it also registers a child `mediatek-dp-phy` platform device.
- Risks: the file embeds a lot of policy and hardware assumptions: training fallback heuristics, fixed 8bpc output, YUV422 bandwidth workaround, hard-coded AUX timing delays, and SMC-based mute control; mode validation depends on cached training capability state, so correctness relies on capability parsing having happened earlier.
- Study notes: useful reading order is AUX transfer path (`mtk_dp_aux_*`), training path (`mtk_dp_training`, `mtk_dp_train_cr`, `mtk_dp_train_eq`), then bridge enable/disable flow; eDP and external DP diverge significantly in probe, HPD, and power sequencing.
