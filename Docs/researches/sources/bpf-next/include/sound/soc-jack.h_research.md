# Research: sources/bpf-next/include/sound/soc-jack.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-jack.h`
- Purpose: ASoC jack abstraction, including pins, voltage zones, and GPIO-backed detection.
- Important symbols/config: `snd_soc_jack_pin`, `snd_soc_jack_zone`, `snd_soc_jack_gpio`, and `snd_soc_jack` hold reporting state, DAPM pin mappings, voltage classification, delayed GPIO work, and notifier chains; helpers report status, add pins/zones/notifiers/GPIOs, and derive jack type from micbias voltage.
- Dependencies/integration/risk: bridges hardware detection callbacks/GPIOs into ALSA jack state and DAPM pin toggling; non-GPIOLIB builds receive no-op GPIO helpers. Risk is semantic rather than structural: debounce, inversion, wake, and custom `jack_status_check()` behavior all live in caller-supplied data.
