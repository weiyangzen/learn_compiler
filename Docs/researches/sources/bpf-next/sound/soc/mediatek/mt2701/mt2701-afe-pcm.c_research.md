# Research: sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-pcm.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-pcm.c`
Main MT2701 AFE platform driver plus FE/BE DAI definitions, DAPM graph, memif/IRQ descriptors, ISR, runtime PM, and platform probe. Key logic includes sample-rate mapping (`mt2701_afe_i2s_fs()`), I2S startup/prepare/shutdown with `occupied[]` and `on[]` reference counts, special FE handling for `DLM` multichannel playback, BT merge setup, and static descriptor tables `memif_data_array`, `irq_data`, and `mt2701_i2s_data`. It depends heavily on the MediaTek common AFE helpers (`mtk_afe_fe_*`, `mtk_afe_suspend/resume`, `mtk_afe_pcm_platform`), the clock-control unit, regmap access through a parent syscon, and OF match data selecting `mt2701_soc_v1` vs `mt2701_soc_v2`. Risks: `mt2701_i2s_path_enable()` ignores the return value of `mt2701_afe_enable_i2s()`, capture prepare force-enables the playback side for coupled paths, and many route/control tables are register-bit exact, so ABI-level register drift would be hard to detect.
