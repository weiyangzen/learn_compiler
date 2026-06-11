# Research: sources/bpf-next/sound/soc/kirkwood/Kconfig

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/kirkwood/Kconfig`
Purpose: Kconfig for Marvell Kirkwood/Dove/Armada audio support and one specific Armada 370 DB machine driver.

Important symbols/configuration: `CONFIG_SND_KIRKWOOD_SOC` and `CONFIG_SND_KIRKWOOD_SOC_ARMADA370_DB`; the machine driver selects `SND_SOC_CS42L51` and `SND_SOC_SPDIF`.

Dependencies/integration: base SoC driver requires appropriate Marvell architecture configs or `COMPILE_TEST`; board driver layers on top.

Risks/study notes: the split between controller support and the Armada 370 DB card driver mirrors classic ASoC CPU-vs-machine separation.
