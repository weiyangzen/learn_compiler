# Research: sources/bpf-next/arch/arm/mach-omap2/vp44xx_data.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/vp44xx_data.c`
Purpose: OMAP4 VP static data for MPU/IVA/CORE. It mirrors OMAP3 structure but uses 44xx register constants and three VP instances. Integration role: supplies the per-domain VP metadata used by OMAP4/5 voltage-domain objects. Risks/study: OMAP5 reuse elsewhere means 44xx definitions become a shared dependency beyond pure 44xx.
