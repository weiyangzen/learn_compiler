# Research: sources/bpf-next/sound/soc/mediatek/mt6797/Makefile

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/Makefile`
Kbuild manifest for MT6797 support. The platform composite `snd-soc-mt6797-afe.o` aggregates AFE core, clock logic, and three sub-DAI implementation objects (`pcm`, `hostless`, `adda`); the machine driver `mt6797-mt6351.o` is separate behind `CONFIG_SND_SOC_MT6797_MT6351`. Integration role is to reflect the MT6797 design split between common platform infrastructure and sub-DAI registration modules. Study note: if a new MT6797 DAI module is added, it must be both listed here and registered in `dai_register_cbs[]`.
