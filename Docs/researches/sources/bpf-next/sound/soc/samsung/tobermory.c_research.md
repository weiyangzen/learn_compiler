# Research: sources/bpf-next/sound/soc/samsung/tobermory.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/samsung/tobermory.c`
- Purpose: Simpler ASoC machine driver for the Tobermory board using a single WM8962 codec link plus jack detection and DAPM routing.
- Key symbols: global `sample_rate` is updated in `tobermory_hw_params()` and reused by `tobermory_set_bias_level()` to start the codec FLL at `sample_rate * 512`; `_set_bias_level_post()` switches back to 32.768 kHz MCLK and stops the FLL in standby.
- Dependencies/integration: one Samsung I2S <-> WM8962 DAI link, fixed widget/route graph for headphone/speaker/AMIC/DMIC, and `wm8962_mic_detect()` hookup via `tobermory_late_probe()`.
- Risks/study notes: global `sample_rate` is card-wide state and not per-stream; headset jack pin masks look suspicious because `"Headphone"` is registered with `SND_JACK_MICROPHONE` rather than a headphone/lineout bit; bias callbacks hardcode `dai_link[0]`.
