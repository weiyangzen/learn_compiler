# Research: sources/bpf-next/sound/soc/spear/spear_pcm.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spear/spear_pcm.h`
- Purpose: declaration header for the SPEAr PCM registration helper.
- Important symbols/config: exports `devm_spear_pcm_platform_register()`.
- Dependencies/integration/risks: no additional logic; include this where older SPEAr ASoC endpoint drivers need the common DMAengine setup.
