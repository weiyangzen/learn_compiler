# Research: sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-afe-pcm.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-afe-pcm.c`
- Purpose: MT8173 AFE platform driver. It defines register map metadata, memif/IRQ tables, FE/BE DAI drivers, DAPM graph, runtime PM, clock bring-up, and IRQ dispatch for the SoC audio front end.
- Important symbols/configuration: `mt8173_afe_i2s_rates` and `mt8173_afe_i2s_fs()` map sample rates to hardware codes; `memif_data[]` and `irq_data[]` describe DMA/interrupt plumbing; `mt8173_afe_pcm_dais[]` and `mt8173_afe_hdmi_dais[]` expose DL1/VUL/I2S/HDMI DAIs; `mt8173_afe_runtime_resume/suspend()` own core clock and AFE enable sequencing.
- Dependencies: Uses shared MediaTek AFE helpers from `mtk-base-afe.h`, `mtk-afe-platform-driver.h`, and `mtk-afe-fe-dai.h`; all register IO is via `regmap`; codec/machine drivers bind to DAI names like `"DL1"`, `"VUL"`, `"I2S"`, `"HDMI"`, and `"HDMIO"`.
- Integration role: This is the SoC-side anchor for MT8173 machine drivers. Machine drivers only wire cards and codecs; this file owns DMA engines, clock gates, interconnect switches, HDMI/TDM formatting, and period IRQ handling.
- Risks: `mt8173_afe_i2s_prepare()` ignores return values from `mt8173_afe_dais_set_clks()`, so clock-rate failures can be silently followed by register programming. `irq_data[]` contains two entries with `.id = MT8173_AFE_IRQ_DAI`, suggesting duplicated/misaligned IRQ identity for `DAI`/`MOD_DAI`. Runtime-resume error unwinding is asymmetric and appears to miss some previously enabled clocks on later failures.
- Study notes: The DAPM routes show the minimal MT8173 capture/playback matrix: `DL1 -> O03/O04 -> I2S Playback`, `I2S Capture -> I03/I04/I17/I18 -> VUL`, and a separate HDMI FE/BE path through TDM. HDMI uses 32-bit slot framing even though the FE format advertises `S16_LE`.
