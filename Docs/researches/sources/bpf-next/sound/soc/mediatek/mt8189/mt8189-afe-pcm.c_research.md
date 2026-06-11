# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-pcm.c

Source group: `group-004370-da773bb22054`
Grouped report: `Docs/researches/groups/group-004370-da773bb22054_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-pcm.c`
- Purpose: core MT8189 AFE platform driver. It defines PCM hardware capabilities, FE DAI instances, memif/IRQ metadata, DAPM widgets/routes for memory interfaces, regmap policy, runtime PM, IRQ handling, and platform probe/remove.
- Important symbols: `mt8189_afe_hardware` sets generic ALSA limits; `mt8189_rate_transform()` maps sample rates to HW FS codes; `mt8189_set_cm()` and `mt8189_enable_cm_bypass()` program CM0/CM1 capture mux blocks; `mt8189_fe_*` handlers bind ALSA FE streams to memifs/IRQs; `memif_data[]`, `irq_data[]`, and `memif_irq_usage[]` are the main HW topology tables.
- DAPM/configuration role: this file owns a large part of the interconnect graph for UL/DL memifs, CM0/CM1 muxing, pinctrl supplies, and FE DAI exposure (`DL*`, `UL*`, `HDMI`, `UL_CM*`, `UL_ETDM_IN*`). Other DAI files plug into the same graph via shared names like `ADDA Capture`, `I2SIN0`, `PCM 0 Capture`.
- Dependencies: relies on common MediaTek AFE helpers from `../common/mtk-afe-fe-dai.h` and `../common/mtk-afe-platform-driver.h`, plus SoC-specific register/mask definitions from `mt8189-afe-common.h` and routing indices from `mt8189-interconnection.h`.
- Runtime/IRQ flow: probe allocates `struct mtk_base_afe`, initializes clocks, memifs, IRQ descriptors, sub-DAIs, regmap, runtime PM, and registers the component; `mt8189_afe_irq_handler()` scans active memifs and calls `snd_pcm_period_elapsed()` when their assigned IRQ bit is set.
- Risks: `memif_irq_usage[]` is marked `TODO` and several memifs visibly share `MT8189_IRQ_0`, so incorrect period notifications are plausible if the table is unfinished. `CM1_Enable` registers `PRE_PMU | PRE_PMD`, but `ul_cm1_event()` powers down on `SND_SOC_DAPM_POST_PMD`; that teardown branch looks unreachable from the visible widget definition. Large hand-written DAPM tables also carry typo risk.
- Study notes: read this file as the top-level assembly point. The most useful anchors are `mt8189_afe_pcm_dev_probe()`, `mt8189_memif_dai_driver[]`, `mt8189_memif_widgets[]`, `mt8189_memif_routes[]`, and the `memif_data[]`/`irq_data[]` tables.
