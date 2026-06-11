# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-dai-hostless.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-dai-hostless.c`
Registers two hostless DAIs that connect internal playback/capture widgets without host memifs: loopback and speech. The file is mostly DAPM routing glue plus a trivial startup op that applies the platform’s generic PCM hardware constraints via `snd_soc_set_runtime_hwparams()`. Dependencies are the ADDA and PCM widget names exported by sibling sub-DAI modules; integration happens through `mt6797_dai_hostless_register()`. Study note: this file does not touch registers directly, so correctness depends entirely on the surrounding DAPM graph names staying stable.
