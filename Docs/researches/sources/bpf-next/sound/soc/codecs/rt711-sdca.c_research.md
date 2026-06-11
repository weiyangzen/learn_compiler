# Research: sources/bpf-next/sound/soc/codecs/rt711-sdca.c

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt711-sdca.c`
SDCA-flavored ASoC codec driver for RT711: it owns jack/button handling, ALSA controls, DAPM graph, SoundWire stream hookup, and device bring-up via `rt711_sdca_init()`/`rt711_sdca_io_init()`. Important symbols are the indexed MBQ helpers, calibration/jack paths, `rt711_sdca_snd_controls`, DAPM widgets/routes, and PCM hw-params code that maps playback to port 3 and capture to ports 2/4 while programming SDCA sample-frequency entities. Integration depends on `regmap`, `mbq_regmap`, SoundWire slave APIs, ALSA SoC jack/DAPM control flow, and constants from `rt711-sdca.h`; study risks are heavy reliance on string-matching control names, duplicated HID button parsing in two workers, sparse write error checking, and a visible header prototype (`rt711_sdca_jack_detect`) not implemented in this subset.
