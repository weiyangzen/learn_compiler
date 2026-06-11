# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-pcm.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-pcm.c`
Primary MT6797 AFE driver: it provides rate-to-register transforms, FE memif DAI drivers, memif DAPM widgets/routes, memif/IRQ descriptor tables, regmap config, IRQ handling, runtime PM, and sub-DAI aggregation via `mtk_afe_combine_sub_dai()`. Important symbols are `mt6797_general_rate_transform()`, `mt6797_rate_transform()`, `memif_data[]`, `irq_data[]`, `dai_register_cbs[]`, and runtime resume code that initializes `AFE_IRQ_MCU_EN`, memif alignment, 24-bit output mode, and `AFE_ON`. Dependencies are MMIO regmap, common FE platform helpers, and three MT6797 submodules registering ADDA/PCM/hostless DAIs. Risks: unsupported sample rates silently fall back to 48 kHz register codes with only a warning, and runtime suspend busy-waits up to 100000 iterations for `AFE_ON_RETM` to clear.
