# Research: sources/bpf-next/arch/arm/mach-at91/Kconfig

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-at91/Kconfig`
Large AT91/Microchip platform Kconfig defining SoC families, PM/clocksource options, helper capability symbols, and family aggregation symbols (`SOC_SAM_V4_V5`, `SOC_SAMA5`, `SOC_SAMA7`, etc.). Important integration detail is how it selects PM, SRAM, IRQ, clock, and timer infrastructure across many families; this file is the configuration matrix for the AT91 subtree.
