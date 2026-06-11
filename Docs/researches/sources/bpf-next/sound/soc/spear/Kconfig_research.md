# Research: sources/bpf-next/sound/soc/spear/Kconfig

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spear/Kconfig`
- Purpose: Kconfig menu for SPEAr SoC audio blocks.
- Important symbols/config: `SND_SPEAR_SOC` enables the common PCM layer and selects generic DMAengine PCM; `SND_SPEAR_SPDIF_OUT` and `_IN` build the endpoint drivers.
- Dependencies/integration/risks: modular split reflects older platform-data style ASoC integration rather than OF-centric binding.
