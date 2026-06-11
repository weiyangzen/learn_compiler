# Research: sources/bpf-next/arch/arm/mach-omap2/cm33xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm33xx.h`
AM33xx CM base/instance/offset macros and a few absolute register-address helpers for common CM registers. It is the address dictionary used by AM33xx data tables and the AM33xx backend. Study note: unlike the OMAP4+ partitioned scheme, AM33xx exposes a single `cm_base`, so `cm_inst` is enough to locate a clockdomain register.
