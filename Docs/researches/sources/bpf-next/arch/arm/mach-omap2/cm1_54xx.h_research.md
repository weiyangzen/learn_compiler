# Research: sources/bpf-next/arch/arm/mach-omap2/cm1_54xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm1_54xx.h`
OMAP54xx CM1-equivalent address map for the `CM_CORE_AON` partition, including base address, instance offsets, and per-clockdomain offset macros. It is consumed by `clockdomains54xx_data.c` and the OMAP4+ backend. Study note: all `*_CDOFFS` are relative to instance base, matching the `prcm_partition/cm_inst/clkdm_offs` tuple used throughout OMAP4+.
