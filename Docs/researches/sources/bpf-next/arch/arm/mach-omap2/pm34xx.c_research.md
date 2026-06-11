# Research: sources/bpf-next/arch/arm/mach-omap2/pm34xx.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pm34xx.c`
Purpose: main OMAP3 PM implementation covering idle, suspend, context save/restore, errata handling, PRCM wake IRQs, and powerdomain target-state policy. Important symbols are `omap_sram_idle()`, `omap3_pm_suspend()`, `omap3_pm_init()`, the per-domain `power_state` list, errata setup in `pm_errata_configure()`, and secure-context handling in `omap3_save_secure_ram_context()`. Dependencies are extensive: powerdomains, clockdomains, PRM/CM/SDRC/control/VC helpers, SRAM routines, CPU suspend, interrupt controller save/restore, and secure monitor services. Risks are high because this is stateful low-level PM code: many SoC errata branches, hard loops on secure-RAM save failure, coupled CORE/PER/NEON domain sequencing, and subtle off-mode policy driven by board PMIC DT presence.
