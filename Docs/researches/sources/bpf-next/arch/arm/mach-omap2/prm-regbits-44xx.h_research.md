# Research: sources/bpf-next/arch/arm/mach-omap2/prm-regbits-44xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-44xx.h`
- Purpose: OMAP44xx PRM bit definitions for reset sources, voltage management, IO wakeup, powerdomain state fields, and VP transaction status.
- Important symbols: `OMAP4430_GLOBAL_WUEN_MASK`, `OMAP4430_WUCLK_CTRL_MASK`, `OMAP4430_LASTPOWERSTATEENTERED_MASK`, `OMAP4430_LOWPOWERSTATECHANGE_MASK`, `OMAP4430_VP_*_TRANXDONE_ST_MASK`.
- Dependencies/integration: used by `prm44xx.c` and `prminst44xx.c` for reset-source translation, PRCM IO wakeup handling, and powerdomain operations.
- Risks/study notes: several masks are overloaded across reset, VP, and powerdomain code paths, so wrong offset pairing would be subtle and dangerous.
