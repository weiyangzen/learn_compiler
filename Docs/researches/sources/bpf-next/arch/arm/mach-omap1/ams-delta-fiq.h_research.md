# Research: sources/bpf-next/arch/arm/mach-omap1/ams-delta-fiq.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/ams-delta-fiq.h`
Purpose: public header for the Amstrad Delta FIQ subsystem. Important symbols: `INT_DEFERRED_FIQ`, `DEFERRED_FIQ_IH_BASE`, external assembly labels, and `ams_delta_init_fiq()`. Dependencies: OMAP IRQ numbering (`irqs.h`) and platform types. Integration role: binds the board file and FIQ setup code to the assembly handler and chosen deferred IRQ line. Risks/study notes: the base-handler selection is compile-time macro logic, so changes to IRQ layout headers would affect this file indirectly.
