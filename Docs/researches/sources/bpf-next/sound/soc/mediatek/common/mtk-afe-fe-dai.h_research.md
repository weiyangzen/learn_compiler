# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-afe-fe-dai.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-fe-dai.h`
Purpose: public declarations for the MediaTek FE DAI and memif helper layer.

Important symbols/configuration: prototypes for `mtk_afe_fe_*`, dynamic IRQ helpers, suspend/resume helpers, and memif programming functions; exports `mtk_afe_fe_ops`.

Dependencies/integration: included by MediaTek SoC-specific AFE implementations.

Risks/study notes: the API surface is intentionally broad; most SoC drivers will depend on both the DAI ops table and several direct memif helpers.
