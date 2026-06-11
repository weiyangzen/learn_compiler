# Research: sources/bpf-next/sound/soc/codecs/pcm186x.c

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm186x.c`
- Main ASoC codec implementation for PCM186x ADCs: exposes controls/DAPM graphs, configures serial audio format and clocks, manages regulators and bias transitions, and exports shared `pcm186x_probe()`/`pcm186x_regmap`.
- Important symbols: `struct pcm186x_priv`, `pcm186x_hw_params()`, `pcm186x_set_fmt()`, `pcm186x_set_tdm_slot()`, `pcm186x_set_bias_level()`, `soc_codec_dev_pcm1863`, `soc_codec_dev_pcm1865`, `pcm186x_regmap`, `pcm186x_probe()`. Dependencies include regulator bulk APIs, regcache/regmap, and ASoC control/DAPM/DAI frameworks.
- Risks/study notes: `priv->is_tdm_mode` is only ever set true in `pcm186x_set_fmt()` and never explicitly cleared for I2S/Left-justified reconfiguration; `priv->tdm_offset += 1` for `DSP_A` can accumulate across repeated `.set_fmt()` calls. Clock-divider writes in provider mode assume `sysclk/(div_lrck*rate)` is valid, and the visible core never uses the passed `irq`.
