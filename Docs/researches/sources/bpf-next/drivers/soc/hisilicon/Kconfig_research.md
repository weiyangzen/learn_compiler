# Research: sources/bpf-next/drivers/soc/hisilicon/Kconfig

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/hisilicon/Kconfig`
- Purpose: Kconfig for Kunpeng HCCS support.
- Important symbols/config: `CONFIG_KUNPENG_HCCS`, depends on `ACPI`, `PCC`, and `ARM64 || COMPILE_TEST`.
- Dependencies/integration: exposes sysfs/firmware-driven health and power-management support for HCCS.
- Risks/study notes: explicitly firmware/PCC-dependent; not useful on DT-only systems.
