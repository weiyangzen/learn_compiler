# Research: sources/bpf-next/arch/arm/mach-sunxi/Kconfig

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sunxi/Kconfig`
- Purpose: Kconfig for Allwinner ARM SoCs across ARMv5 and ARMv7 families.
- Important symbols/config: `ARCH_SUNXI` selects reset, GPIO, pinctrl, OPP, timers; per-family `MACH_SUN4I`...`MACH_SUN9I`; hidden `ARCH_SUNXI_MC_SMP` enables multi-cluster SMP support for sun8i/sun9i when `SMP`.
- Dependencies/integration: ties SoC families to timer/interrupt-controller selections and enables extra multi-cluster machinery.
- Risks/study notes: two SMP paths exist in this subset: simple single-cluster `platsmp.c` and complex multi-cluster `mc_smp.c`.
