# Research: sources/bpf-next/sound/soc/rockchip/rockchip_spdif.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_spdif.c`
Purpose: Rockchip SPDIF playback driver with regmap-backed runtime PM and IEC958 channel-status programming. Key symbols: `struct rk_spdif_dev`, `rk_spdif_hw_params()`, `rk_spdif_trigger()`, `rk_spdif_set_sysclk()`, `rk_spdif_probe()`, and match-data enum `rk_spdif_type`. Dependencies/integration: uses `snd_pcm_create_iec958_consumer_hw_params()`, DMAengine PCM, `rockchip_spdif.h`, optional GRF syscon on RK3288, and OF compatibles for multiple SoCs; registers one playback-only DAI/component. Risks/study notes: format support is narrow and write-side only; divider selection assumes `mclk / (128*fs)` is acceptable; RK3288 has a hardcoded GRF quirk selecting the 8-channel solution.
