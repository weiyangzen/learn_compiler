# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-afe-platform-driver.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-platform-driver.h`
Purpose: public declarations for the MediaTek PCM platform component and DAI aggregation helpers.

Important symbols/configuration: `AFE_PCM_NAME`, `mtk_afe_pcm_platform`, and prototypes for `mtk_afe_pcm_pointer()`, `mtk_afe_pcm_new()`, `mtk_afe_combine_sub_dai()`, `mtk_afe_add_sub_dai_control()`.

Dependencies/integration: included by MediaTek SoC platform drivers.

Risks/study notes: the `AFE_PCM_NAME` constant is later used for component lookup in other common code.
