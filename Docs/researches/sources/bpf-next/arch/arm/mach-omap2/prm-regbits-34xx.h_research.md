# Research: sources/bpf-next/arch/arm/mach-omap2/prm-regbits-34xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-34xx.h`
- Purpose: OMAP3430 PRM bit definitions spanning voltage processor/controller, wake group selects, reset causes, IO-chain wakeup, and memory-state tracking.
- Important symbols: `OMAP3430_VP1_TRANXDONE_ST_MASK`, `OMAP3430_EN_IO_CHAIN_MASK`, `OMAP3430_GLOBAL_COLD_RST_MASK`, `OMAP3430_PM_WKEN_DSS_EN_DSS_MASK`, `OMAP3430ES2_SAVEANDRESTORE_SHIFT`.
- Dependencies/integration: central to `prm3xxx.c` for VP IRQ handling, PM setup, reset decoding, wakeup routing, and SAR support.
- Risks/study notes: broad scope and ES-specific bits; comments already note generational variants (`ES2`, `3630`) that matter for correct behavior.
