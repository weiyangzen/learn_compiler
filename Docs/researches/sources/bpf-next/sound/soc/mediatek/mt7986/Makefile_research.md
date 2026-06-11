# Research: sources/bpf-next/sound/soc/mediatek/mt7986/Makefile

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt7986/Makefile`
Build manifest for MT7986 audio. The platform composite `snd-soc-mt7986-afe.o` includes AFE core plus the ETDM DAI implementation, and a separate WM8960 machine driver is built behind `CONFIG_SND_SOC_MT7986_WM8960`. Integration role mirrors newer MediaTek drivers: one platform object with modular DAI registration and a small board-specific machine driver. Study note: no dedicated clock object is built because clock logic lives inside `mt7986-afe-pcm.c`.
