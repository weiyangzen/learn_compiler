# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-afe-platform-driver.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-platform-driver.c`
Purpose: shared MediaTek PCM platform component and sub-DAI aggregation utilities.

Important symbols/configuration: `mtk_afe_combine_sub_dai()` flattens a linked list of sub-DAI providers into one `afe->dai_drivers` array; `mtk_afe_add_sub_dai_control()` installs controls/widgets/routes; `mtk_afe_pcm_pointer()` reads memif base/current registers to derive ALSA position; `mtk_afe_pcm_new()` allocates managed DMA buffers. Exported component is `mtk_afe_pcm_platform`.

Dependencies/integration: depends on `struct mtk_base_afe` and its sub-dai list, memif metadata, and the regmap-backed memif register layout. Intended to be registered by SoC AFE drivers as the PCM platform component named `AFE_PCM_NAME`.

Risks/study notes: `mtk_afe_pcm_pointer()` logs errors and returns zero if base/current registers read as zero, so hw pointer glitches collapse to silence from ALSA’s perspective. The component probe only adds sub-DAI widgets/routes if `sub_dais` was initialized, allowing minimal configurations.
