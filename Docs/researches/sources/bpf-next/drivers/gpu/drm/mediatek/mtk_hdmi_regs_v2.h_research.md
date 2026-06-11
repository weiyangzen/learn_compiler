# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_regs_v2.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_regs_v2.h`
Purpose: register/bit definitions for MediaTek HDMI v2, including top-level packet registers, audio IP, DDC/HDCP blocks, and TX config offsets for different SoCs. Important symbols: `TOP_INFO_*`, `AIP_*`, DDC/HPD/HDCP register fields, `HDMITX_CONFIG_MT8188/MT8195`, and `enum mtk_hdmi_ddc_v2_cmds`. Dependencies: consumed by both `mtk_hdmi_ddc_v2.c` and `mtk_hdmi_v2.c`. Integration role: serves as the ABI description for the newer HDMI block, especially infoframe formatting and DDC commands. Risks/study notes: include guard name `_MTK_HDMI_REGS_H` collides textually with the v1 header’s guard style, though filenames differ; packet layout helpers in the driver depend on exact byte packing implied here.
