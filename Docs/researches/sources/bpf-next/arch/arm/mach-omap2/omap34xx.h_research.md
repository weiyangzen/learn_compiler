# Research: sources/bpf-next/arch/arm/mach-omap2/omap34xx.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap34xx.h`
- Purpose: base physical address definitions for OMAP34xx/AM33xx-related reused regions.
- Important symbols: L3/L4/WK/PER/EMU bases, PRM/CM/SCM/GPMC/SMS/SDRC, mailbox, USB, ISP, security blocks.
- Integration role: shared physical constants for mapping and low-level drivers.
- Study notes: also defines `L4_WK_AM33XX_BASE`, showing header reuse across adjacent families.
