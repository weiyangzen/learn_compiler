# Research: sources/bpf-next/arch/arm/mach-omap1/irqs.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/irqs.h`
Purpose: central legacy IRQ-number map for OMAP1 families, including variant-specific aliases and GPIO/MPUIO ranges. Important symbols: hundreds of `INT_*` macros, `IH2_BASE`, `OMAP_IRQ_END`, `OMAP_IRQ_BIT()`. Dependencies/integration: consumed throughout mach and driver glue for resource tables and wakeup masking. Risks/study notes: this is a static numbering contract; many values differ by chip family, so callers must pair the right macro set with CPU detection rather than assuming one universal map.
