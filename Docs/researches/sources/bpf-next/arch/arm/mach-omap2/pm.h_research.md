# Research: sources/bpf-next/arch/arm/mach-omap2/pm.h

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pm.h`
Purpose: shared PM declarations, errata flags, optional feature stubs, and public helper prototypes across OMAP PM code. Important symbols are the exported suspend/idle helpers, `enable_off_mode`, errata bit definitions for OMAP3/4 families, and config-guarded inline stubs for SmartReflex/TWL/CPCAP/suspend APIs. Dependencies are mostly other OMAP PM/powerdomain headers; integration role is the PM subsystem contract surface. Risk/study note: this header mixes runtime flags, assembly-entry prototypes, and optional stubs, so config-dependent behavior changes materially at compile time.
