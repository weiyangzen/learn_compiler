# Research: sources/bpf-next/sound/soc/loongson/Makefile

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/Makefile`
Purpose: Kbuild rules for Loongson card, I2S core, transport-specific frontends, DMA component, and AC97 controller.

Important symbols/configuration: PCI build combines `loongson_i2s_pci.o loongson_dma.o`; platform build uses `loongson_i2s_plat.o`; both also link shared `loongson_i2s.o`. Machine driver `snd-soc-loongson-card.o` and `loongson1_ac97.o` are separate targets.

Dependencies/integration: reveals architectural split between shared controller logic and bus-specific wrappers.

Risks/study notes: `snd-soc-loongson-i2s.o` is built in both PCI and platform configurations, so symbol exports from `loongson_i2s.c` are central.
