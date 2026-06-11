# Research: sources/bpf-next/drivers/pmdomain/ti/Makefile

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/ti/Makefile`
Purpose: build glue for TI power-domain drivers. It always builds `omap_prm.o` with `CONFIG_OMAP2PLUS_PRM` and conditionally builds `ti_sci_pm_domains.o` with `CONFIG_TI_SCI_PM_DOMAINS`. Integration role: parallel support for hardware-register and firmware-mediated TI PM control.
