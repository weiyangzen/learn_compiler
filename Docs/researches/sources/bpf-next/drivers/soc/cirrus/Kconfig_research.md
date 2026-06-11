# Research: sources/bpf-next/drivers/soc/cirrus/Kconfig

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/cirrus/Kconfig`
- Purpose: enables the Cirrus EP93xx SoC support driver on `ARCH_EP93XX`.
- Important symbols/config: `EP93XX_SOC` selects `SOC_BUS` and `AUXILIARY_BUS`, defaults `y`.
- Dependencies/integration: intended to support locked register access for reset, pinctrl, and clock auxiliary devices.
- Risks: feature is architecture-scoped; no module option.
