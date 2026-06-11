# Research: sources/bpf-next/drivers/soc/loongson/Kconfig

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/loongson/Kconfig`
- Purpose: Kconfig for Loongson-2 GUTS and PM controller support.
- Important symbols/config: `CONFIG_LOONGSON2_GUTS` selects `SOC_BUS`; `CONFIG_LOONGSON2_PM` depends on `LOONGARCH && OF` and built-in input support.
- Dependencies/integration: GUTS is a SoC identification block; PM covers DTS-based suspend/power button support.
- Risks/study notes: PM is `bool`, not module-capable, which matches its suspend-path role.
