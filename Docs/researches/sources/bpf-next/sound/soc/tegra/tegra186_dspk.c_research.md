# Research: sources/bpf-next/sound/soc/tegra/tegra186_dspk.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra186_dspk.c`
- Purpose: ASoC driver for the Tegra186 digital speaker controller, converting PCM from AHUB/CIF into oversampled 1-bit PDM-like output for speaker codecs.
- Key symbols/config: `tegra186_dspk` caches user-selected FIFO threshold, OSR, LR polarity, channel mode, and mono/stereo conversions; `tegra186_dspk_hw_params()` sets CIF shape, clamps FIFO threshold, derives the DSPK clock as `OSR * sample_rate * 4`, updates `CORE_CTRL`, and relies on runtime PM to gate the hardware clock.
- Integration/risks/study notes: Depends on `tegra186_dspk.h`, `tegra_cif.h`, regmap cache, and a `"dspk"` clock; DAI topology is asymmetric, with a front `DSPK-CIF` path and a `DSPK-DAP` playback path that actually runs `hw_params`; user controls only mutate software state until stream setup, and resume ignores `regcache_sync()` failure.
