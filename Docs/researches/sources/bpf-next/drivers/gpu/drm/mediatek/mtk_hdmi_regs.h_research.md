# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_regs.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_regs.h`
Purpose: register map and bitfield definitions for legacy MediaTek HDMI v1 hardware. Important symbols: GRL audio/infoframe/control registers, system config registers (`HDMI_SYS_CFG1C`, `HDMI_SYS_CFG20`), audio format bits, and secure monitor call constant `MTK_SIP_SET_AUTHORIZED_SECURE_REG`. Dependencies: used almost entirely by `mtk_hdmi.c`; semantics assume regmap access. Integration role: isolates magic offsets/bit masks from the driver logic. Risks/study notes: duplicate macro name `GRL_INT_MASK` appears twice with same value; names reflect hardware rather than DRM concepts, so tracing a feature usually requires following register writes in the driver.
