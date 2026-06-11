# Research: sources/bpf-next/arch/arm/mach-omap2/cm-regbits-34xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-34xx.h`
OMAP3430 CM bit definitions, especially the `CLKTRCTRL_*` masks and the OMAP3 clockstate mode constants `OMAP34XX_CLKSTCTRL_DISABLE_AUTO/FORCE_SLEEP/FORCE_WAKEUP/ENABLE_AUTO`. It underpins both OMAP3 clockdomain control and AM33xx/OMAP4 code paths that reuse those mode encodings. Risk/study note: many field names are revision-specific (`ES1`, `ES2`) and encode register-layout quirks directly into symbol names.
