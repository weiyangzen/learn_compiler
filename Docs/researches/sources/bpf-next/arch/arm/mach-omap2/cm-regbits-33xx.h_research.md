# Research: sources/bpf-next/arch/arm/mach-omap2/cm-regbits-33xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-33xx.h`
AM33xx CM register-field catalog covering `CLKTRCTRL`, `IDLEST`, `MODULEMODE`, various divider fields, and optional clock gates. This header feeds `cm33xx.c` and AM33xx/TI81xx data tables, especially for clockdomain state transitions and module enable/disable logic. Study note: it is broad and not clockdomain-specific; only a small subset (`AM33XX_CLKTRCTRL_MASK`, `AM33XX_IDLEST_MASK`, `AM33XX_MODULEMODE_MASK`) is central to the subset here.
