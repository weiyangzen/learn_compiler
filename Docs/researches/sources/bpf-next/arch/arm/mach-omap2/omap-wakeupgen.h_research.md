# Research: sources/bpf-next/arch/arm/mach-omap2/omap-wakeupgen.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-wakeupgen.h`
- Purpose: register-offset header for WakeupGen and AuxCoreBoot.
- Important symbols: `OMAP_WKG_ENB_*`, `OMAP_AUX_CORE_BOOT_{0,1}`, `OMAP_AMBA_IF_MODE`, `OMAP_PTMSYNCREQ_*`, and helper prototypes.
- Integration role: shared register ABI for wakeupgen, SMP, hotplug, and secure startup code.
- Study notes: comments note OMAP4 and OMAP5 share the same wakeupgen base.
