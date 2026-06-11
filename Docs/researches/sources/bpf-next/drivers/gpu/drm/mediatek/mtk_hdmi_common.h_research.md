# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_common.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_hdmi_common.h`
Purpose: shared type and API header for MediaTek HDMI drivers. Important symbols: audio enums, `struct hdmi_audio_param`, version/config descriptors `struct mtk_hdmi_ver_conf` and `struct mtk_hdmi_conf`, runtime state carrier `struct mtk_hdmi`, and exported helper prototypes. Dependencies: DRM bridge/EDID/core types, HDMI codec, PHY, regmap, I2C, and Linux device abstractions. Integration role: defines the common object layout used by both HDMI v1 and v2 source files and by the common library. Risks/study notes: `struct mtk_hdmi` mixes bridge state, hardware resources, audio state, and HPD callback plumbing in one object, so lifecycle ordering matters; `curr_conn` is only valid when enabled.
