# Research: sources/bpf-next/include/sound/soc-dpcm.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-dpcm.h`
- Purpose: Dynamic PCM FE/BE linkage state machine and helper API.
- Important symbols/config: enums define update origin, link state, runtime PCM state, and trigger ordering; `struct snd_soc_dpcm` links one FE runtime to one BE runtime; `struct snd_soc_dpcm_runtime` tracks BE/FE client lists, users, stored `hw_params`, state, pending trigger, and pause/start counts; macros iterate FE/BE relationships.
- Dependencies/integration/risk: integrates DAPM-derived paths with runtime FE/BE activation, hw_params propagation, and trigger sequencing. Risk is state-machine fragility: the header exposes many rollback/unwind helpers, and there is a visible prototype typo `int dpcm_be_dai_hw_params(struct snd_soc_pcm_runtime *fe, int tream);` that reminds you this surface is easy to misuse.
