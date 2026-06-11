# Research: sources/bpf-next/sound/soc/mediatek/mt8173/Makefile

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8173/Makefile`
MT8173 Kbuild file only. It builds a single platform driver object `mt8173-afe-pcm.o` under `CONFIG_SND_SOC_MT8173` and several codec/machine drivers under codec-specific Kconfig symbols (`MAX98090`, `RT5650`, `RT5514`, `RT5676`). Integration role is purely build configuration. Study note: this subset does not include the referenced `.c` sources, so only the module composition can be analyzed here.
