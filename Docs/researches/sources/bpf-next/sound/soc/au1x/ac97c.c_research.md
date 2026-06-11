# Research: sources/bpf-next/sound/soc/au1x/ac97c.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/ac97c.c`
- Purpose: ASoC CPU DAI driver for the older Au1000/Au1500/Au1100 AC97 controller, including raw AC97 bus ops.
- Important symbols: raw register accessors `RD/WR`; AC97 read/write/reset helpers with retry loops and controller-specific timing; global singleton `ac97c_workdata` bridges ALSA AC97 bus ops back to the device context.
- Dependencies/integration: uses `psc.h` only for the shared `au1xpsc_audio_data` struct, but talks to a different AC97 block with file-local register definitions; DAI startup exports DMA IDs to the PCM DMA component.
- Risks: the singleton `ac97c_workdata` means only one active controller is supported; AC97 register transactions are polling-heavy and rely on short timing windows described as errata-sensitive.
- Study notes: probe powers up the controller, programs valid AC97 slots 3/4 for stereo, installs global AC97 bus ops, then registers a component/DAI pair named `alchemy-ac97c`.
