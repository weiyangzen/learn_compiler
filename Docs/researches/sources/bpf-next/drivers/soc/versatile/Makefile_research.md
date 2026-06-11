# Research: sources/bpf-next/drivers/soc/versatile/Makefile

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/versatile/Makefile`
- Purpose: builds the Integrator and RealView SoC ID drivers.
- Important symbols/configuration: `obj-$(CONFIG_SOC_INTEGRATOR_CM) += soc-integrator.o`, `obj-$(CONFIG_SOC_REALVIEW) += soc-realview.o`.
- Dependencies/integration: mirrors the Kconfig symbols directly.
- Risks: none.
- Study notes: straightforward dispatch Makefile.
