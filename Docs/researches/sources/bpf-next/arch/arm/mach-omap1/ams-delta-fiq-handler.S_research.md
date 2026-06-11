# Research: sources/bpf-next/arch/arm/mach-omap1/ams-delta-fiq-handler.S

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/ams-delta-fiq-handler.S`
Purpose: hand-written FIQ handler for Amstrad Delta keyboard/modem/hook-switch GPIOs. Important symbols: `qwerty_fiqin_start`/`_end`, GPIO and IRQ bit masks, shared buffer offsets derived from `linux/platform_data/ams-delta-fiq.h`, and a size assertion against the fixed FIQ vector space. Dependencies: OMAP interrupt controller/GPIO register layout and the exact shared-buffer ABI used by `ams-delta-fiq.c`. Integration role: handles keyboard serial bit capture in FIQ context, counts other GPIO events, and posts a deferred IRQ. Risks/study notes: extremely layout-sensitive and tightly coupled to C-side buffer indices; any buffer structure drift or GPIO register semantic change will break it.
