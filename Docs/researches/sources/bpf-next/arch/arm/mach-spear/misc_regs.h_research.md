# Research: sources/bpf-next/arch/arm/mach-spear/misc_regs.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/misc_regs.h`
Tiny header exposing `DMA_CHN_CFG` at `MISC_BASE + 0x0A0` for SPEAr3xx DMA mux control. It is only a register alias layer used by `pl080.c`.
