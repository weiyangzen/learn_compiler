# Research: sources/bpf-next/include/sound/sdca_jack.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sdca_jack.h`
- Purpose: jack-detection support for SDCA interrupt handlers.
- Important symbols/config: `struct jack_state` persists the ALSA control and `snd_soc_jack` pointer across interrupts; exported helpers are `sdca_jack_alloc_state()`, `sdca_jack_process()`, `sdca_jack_set_jack()`, and `sdca_jack_report()`.
- Dependencies/integration/risk: integrates SDCA interrupt objects with ASoC jack reporting and likely GE/terminal state changes. Risk is that the header only exposes the small state carrier, so lifetime and ownership of `kctl`/`jack` are external and must outlive interrupt use.
