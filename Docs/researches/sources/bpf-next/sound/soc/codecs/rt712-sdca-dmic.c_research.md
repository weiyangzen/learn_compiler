# Research: sources/bpf-next/sound/soc/codecs/rt712-sdca-dmic.c

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt712-sdca-dmic.c`
Standalone RT712 SDCA DMIC driver: it exposes only the microphone-array function, with its own regmaps, DAPM graph, multi-channel gain/mute controls, SoundWire port-2 capture stream, and minimal bring-up/resume logic. Important pieces are the dual regmap configs, `rt712_sdca_dmic_io_init()`, 4-channel FU1E/FU15 controls, DMIC muxes, and `rt712_sdca_dmic_hw_params()` which supports up to 4 capture channels and programs CS1F/CS1C sample-rate entities. Biggest visible risk is type confusion in `rt712_sdca_dmic_set_gain_get/put()` where driver data is cast to `struct rt712_sdca_priv` instead of `struct rt712_sdca_dmic_priv`; `mbq_regmap` access likely works by layout, but `slave` access is offset-sensitive and looks unsafe.
