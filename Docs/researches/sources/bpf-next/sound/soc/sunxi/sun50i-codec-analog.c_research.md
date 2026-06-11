# Research: sources/bpf-next/sound/soc/sunxi/sun50i-codec-analog.c

Source group: `group-004395-b9ef5f9504aa`
Grouped report: `Docs/researches/groups/group-004395-b9ef5f9504aa_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun50i-codec-analog.c`
Purpose: companion analog-controls driver for the Allwinner A64 internal codec, separate from the digital codec block. It exposes mixers, gains, headphone/lineout/earpiece routing, microphone bias, and ADC/DAC analog widgets through ASoC/DAPM.

Important symbols/configuration: the file defines the analog register map in byte-sized offsets, then builds ASoC controls (`sun50i_a64_codec_controls`), route enums for headphone/lineout/earpiece source selection, DAPM widgets/routes, and bias-level behavior in `sun50i_a64_codec_set_bias_level()`. `sun50i_codec_hbias_event()` explicitly synchronizes MIC ADC enable with HBIAS power events. Probe initializes the regmap via `sun8i_adda_pr_regmap_init()`, configures optional internal bias resistor from firmware properties, and presets microphone-detect ADC timing.

Dependencies: ALSA SoC/DAPM/TLV, regmap, platform resources, and the helper header `sun8i-adda-pr-regmap.h` for the unusual analog register access method.

Integration role: this is not a standalone PCM engine. It is an auxiliary analog component meant to be linked by the digital codec/card driver, providing the analog-side widgets and controls absent from the digital block.

Risks: functionality is tightly coupled to the helper regmap backend and to cross-component DAPM/card-level linking; the comment explicitly notes that DAC/ADC widgets must be manually connected at card level because digital and analog belong to separate DAPM contexts. Firmware properties materially affect jack-bias behavior.

Study notes: focus on the separation of concerns: digital streaming is elsewhere, while this file only models analog routing/power. Bias management and headset-bias/jack-detect handling are the most integration-sensitive pieces.
