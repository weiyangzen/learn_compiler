# Research: sources/bpf-next/arch/arm/mach-omap2/cm-regbits-24xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-24xx.h`
24xx CM bit definitions: `AUTOSTATE_*` masks, idle-status shifts, PLL autoidle fields, and clocksource selectors used by both data tables and low-level CM code. It has no logic, but its masks are ABI-like constants for register programming in `cm2xxx.c` and the OMAP2 clockdomain backend. Study note: several masks are single-bit mode selectors, so callers rely on `__ffs(mask)` patterns rather than fixed literal shifts.
