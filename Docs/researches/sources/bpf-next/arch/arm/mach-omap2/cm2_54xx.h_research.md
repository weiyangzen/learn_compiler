# Research: sources/bpf-next/arch/arm/mach-omap2/cm2_54xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm2_54xx.h`
OMAP54xx `CM_CORE` address map, analogous to `cm2_44xx.h` but with OMAP54xx domain names and offsets. It supplies all non-AON instance bases and per-domain `CDOFFS` used by the generated OMAP54xx clockdomain table. Study note: domain names and offset grouping (`L3MAIN*`, `MIPIEXT`, `L4PER`, `L4SEC`) closely mirror the topology in `clockdomains54xx_data.c`.
