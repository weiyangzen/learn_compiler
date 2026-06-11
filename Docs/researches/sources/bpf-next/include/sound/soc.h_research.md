# Research: sources/bpf-next/include/sound/soc.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc.h`
- Purpose: umbrella ASoC header exposing the main public kernel API, core structures, control-construction macros, OF helpers, registration functions, and lock helpers.
- Important symbols/config: major runtime objects are `snd_soc_card`, `snd_soc_pcm_runtime`, `snd_soc_dai_link`, `snd_soc_dai_link_component`, `snd_soc_codec_conf`, `snd_soc_aux_dev`, `soc_mixer_control`, `soc_bytes`, and `soc_enum`; the header also defines a very large family of `SOC_*` and `SND_SOC_*` control-builder macros, card/component registration APIs, runtime math helpers, DAI-link definition macros, OF parsing helpers, and DAPM/DPCM mutex wrappers.
- Dependencies/integration/risk: this is the central integration surface joining cards, components, DAIs, DAPM, DPCM, topology, AC97, OF, controls, and PM. Study note: most machine and codec drivers anchor on four concepts from this file family: `snd_soc_card`, `snd_soc_dai_link`, `snd_soc_pcm_runtime`, and the kcontrol-building macros; risks come from its breadth, heavy macro use, and fields whose lifetimes are managed across multiple layers.
