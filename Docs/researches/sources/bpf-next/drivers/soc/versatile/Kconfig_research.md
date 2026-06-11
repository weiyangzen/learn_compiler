# Research: sources/bpf-next/drivers/soc/versatile/Kconfig

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/versatile/Kconfig`
- Purpose: config menu for ARM Versatile-family SoC identification drivers.
- Important symbols/configuration: `CONFIG_SOC_INTEGRATOR_CM` and `CONFIG_SOC_REALVIEW`, both `select SOC_BUS` and depend on the corresponding architecture or `COMPILE_TEST`.
- Dependencies/integration: controls building of Integrator and RealView soc-bus helpers.
- Risks: none.
- Study notes: these are lightweight platform metadata drivers.
