# Research: sources/bpf-next/arch/arm/mach-omap2/cm44xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm44xx.h`
Tiny common OMAP4+ CM header defining shared offsets `OMAP4_CM_CLKSTCTRL` and `OMAP4_CM_STATICDEP`, plus the `omap4_cm_init()` prototype. It exists so both data files and `cminst44xx.c` can agree on per-clockdomain register layout across OMAP4/5/DRA7/AM43xx-style backends. Study note: most of the real register map lives in the `cm1_*` / `cm2_*` headers; this file is just the common per-domain structure.
