# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-pcm.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-pcm.c`
- Purpose: Core MT8183 AFE platform driver. It owns rate-code transforms, memif/IRQ descriptors, DAI aggregation, regmap attachment, runtime PM, IRQ handling, and component registration.
- Important symbols/configuration: `mt8183_general_rate_transform()` and `mt8183_rate_transform()` map ALSA rates to hardware fields; `memif_data[]` and `irq_data[]` are generated with macros from register metadata; `dai_register_cbs[]` composes sub-DAI blocks into one component via `mtk_afe_combine_sub_dai()`.
- Dependencies: Uses parent syscon regmap, reset control `"audiosys"`, shared AFE helpers, and local DAI registration functions from `mt8183-afe-common.h`.
- Integration role: This is the MT8183 SoC-side implementation consumed by all MT8183 machine drivers. It exposes FE DAIs like `"DL1"`/`"UL1"`/`"HDMI"` and then combines the sub-DAI drivers for ADDA, I2S, PCM, TDM, and hostless paths.
- Risks: `pm_runtime_get_sync()` during probe is not checked before `regmap_reinit_cache()`. `mt8183_memif_widgets` define mixer controls for some sources that have no corresponding DAPM routes in this file, so parts of the visible control surface may be unroutable without external routes. The regmap volatility list is massive and hand-maintained, so stale register ranges would be easy to introduce.
- Study notes: Probe sequence matters: clocks are initialized first, then the parent syscon regmap is attached and reset, then regcache defaults are captured while runtime PM is force-bypassed, then sub-DAIs are registered and collapsed into one component.
