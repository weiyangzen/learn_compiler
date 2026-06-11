# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-common.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-common.h`
Common MT6797 type/enum header. It defines memif IDs, DAI IDs, IRQ IDs, private data (`struct mt6797_afe_private { struct clk **clk; }`), rate transform APIs, and registration hooks for the sub-DAI modules. Dependencies include list/regmap support and the common `mtk-base-afe` framework. Study note: `MT6797_DAI_ADDA = MT6797_MEMIF_NUM` creates contiguous numbering across memifs and DAIs, which the combined AFE framework depends on.
