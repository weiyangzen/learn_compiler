# Research: sources/bpf-next/drivers/pmdomain/ti/Kconfig

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/ti/Kconfig`
Purpose: TI power-management Kconfig aggregation. `OMAP2PLUS_PRM` is an internal bool for OMAP PRM support, while `TI_SCI_PM_DOMAINS` is a user-visible tristate depending on `TI_SCI_PROTOCOL` and selecting genpd support when PM is enabled. Integration role: routes builds to either the legacy OMAP PRM path or the TI SCI firmware path.
