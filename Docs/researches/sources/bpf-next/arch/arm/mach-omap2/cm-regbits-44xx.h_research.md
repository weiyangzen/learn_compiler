# Research: sources/bpf-next/arch/arm/mach-omap2/cm-regbits-44xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-44xx.h`
Auto-generated OMAP44xx bit positions for `STATDEP`, `CLKTRCTRL`, `IDLEST`, and `MODULEMODE`. It is consumed by OMAP4 data tables and `cminst44xx.c` to interpret and program `CM_CLKSTCTRL`, `CM_STATICDEP`, and module clock-control state. Study note: the header is intentionally narrow; most OMAP4 register addressing lives in `cm1_44xx.h` / `cm2_44xx.h`, while this file provides only bitfield coordinates.
