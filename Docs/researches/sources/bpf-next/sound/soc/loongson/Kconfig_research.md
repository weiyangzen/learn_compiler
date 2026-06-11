# Research: sources/bpf-next/sound/soc/loongson/Kconfig

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/Kconfig`
Purpose: Kconfig menu for Loongson sound card, I2S PCI/platform controllers, and Loongson1 AC97.

Important symbols/configuration: `CONFIG_SND_SOC_LOONGSON_CARD`, `CONFIG_SND_SOC_LOONGSON_I2S_PCI`, `CONFIG_SND_SOC_LOONGSON_I2S_PLATFORM`, and `CONFIG_SND_LOONGSON1_AC97`; the options select regmap and generic DMAengine pieces as needed.

Dependencies/integration: separates machine driver, PCI I2S controller, OF/platform I2S controller, and legacy AC97 controller into distinct modules.

Risks/study notes: `SND_SOC_LOONGSON_CARD` auto-selects one controller or the other based on build environment (`PCI` vs `OF`), so card support assumes an appropriate transport layer exists.
