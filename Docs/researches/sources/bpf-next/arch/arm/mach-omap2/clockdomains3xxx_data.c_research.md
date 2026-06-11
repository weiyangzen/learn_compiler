# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains3xxx_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains3xxx_data.c`
Large OMAP3 family topology file covering 3430 ES1/ES2, AM35x variants, wakeup and sleep dependencies, plus deprecated autodep policy arrays. Integration hinges on `omap_rev()`: common domains are always registered, then revision-specific tables and either `clkdm_autodeps` or `clkdm_am35x_autodeps` are loaded before `clkdm_complete_init()`. Risks: many comments document incomplete hardware-dependency modeling, special handling for `CLKDM_MISSING_IDLE_REPORTING`, and autodeps are energy-costly compatibility machinery rather than a preferred design.
