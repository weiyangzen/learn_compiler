# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_ddc_v2.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_ddc_v2.c`
Purpose: HDMI v2 DDC adapter using regmap-backed DDC/HDCP registers and supporting EDID/SCDC access patterns expected by modern DRM helpers. Important symbols: bus recovery helper `mtk_ddc_check_and_rise_low_bus()`, low-level read/write functions `mtk_ddcm_read_hdmi()` and `mtk_ddcm_write_hdmi()`, and I2C adapter entrypoint `mtk_hdmi_ddc_v2_xfer()`. Dependencies: regmap, runtime PM, clock, DRM EDID expectations, and v2 register definitions from `mtk_hdmi_regs_v2.h`. Integration role: child platform device for HDMI v2 populated before `mtk_hdmi_common_probe()`, providing the DDC adapter looked up from connector DT. Risks/study notes: read offset is cached in a local `offset` variable across messages in one transfer because hardware folds offset writes into reads; reads are limited by FIFO chunking and `u8` count semantics; probe does `pm_runtime_get_sync()` with no matching put in this file, implying reliance on devm/runtime teardown.
