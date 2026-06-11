# Research: sources/bpf-next/arch/arm/boot/dts/marvell/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/marvell/Makefile`
- Purpose: declares DTBs for Marvell MMP, Orion5x, Armada 370/375/38x/39x/XP, Dove, and Kirkwood platforms.
- Important symbols/config: multiple `dtb-$(CONFIG_MACH_* / CONFIG_ARCH_*)` lists spanning reference boards, NAS devices, routers, and carrier boards.
- Dependencies/integration: uses both machine-specific and arch-family config symbols; this mirrors the mixed legacy/multiplatform structure of ARM Marvell support.
- Risks/study notes: large manifest with no special flags; study the config-symbol split because different board groups are enabled at different granularity.
