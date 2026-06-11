# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains44xx_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains44xx_data.c`
Auto-generated OMAP4 clockdomain map with static wakeup/sleep dependency arrays and fully populated `struct clockdomain` register coordinates. Important symbols are the many `*_wkup_sleep_deps` arrays and `dep_bit` assignments that feed the OMAP4 backend’s `STATICDEP` programming. Study note: this file is hardware-database derived and should be treated as generated configuration, not hand-maintained logic; consistency with `cm1_44xx.h`, `cm2_44xx.h`, and `cm-regbits-44xx.h` is the main invariant.
