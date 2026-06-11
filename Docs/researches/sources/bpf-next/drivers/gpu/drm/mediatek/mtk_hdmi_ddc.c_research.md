# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_ddc.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_ddc.c`
Purpose: legacy MediaTek HDMI DDC I2C adapter driver implemented directly against DDCM registers. Important symbols: `struct mtk_hdmi_ddc`, register bit helpers `sif_*`, transfer engine `ddcm_trigger_mode()`, per-message read/write handlers, and `mtk_hdmi_ddc_xfer()`. Dependencies: Linux I2C adapter framework, clock control, MMIO resource mapping, and polling via `readl_poll_timeout()`. Integration role: registers an OF-described I2C adapter used later by HDMI EDID/DDC lookup through DT. Risks/study notes: protocol logic is very hardware-specific and ACK decoding is manual; write path only handles a single data byte after address/offset; controller is left clock-enabled for adapter lifetime; errors always force STOP but there is no bus recovery beyond that.
