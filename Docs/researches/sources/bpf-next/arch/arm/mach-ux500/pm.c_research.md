# Research: sources/bpf-next/arch/arm/mach-ux500/pm.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-ux500/pm.c`
- Purpose: Ux500 PRCMU/GIC coupling helpers and minimal suspend registration.
- Important symbols: `prcmu_gic_decouple()`, `prcmu_gic_recouple()`, `prcmu_gic_pending_irq()`, `prcmu_pending_irq()`, `prcmu_is_cpu_in_wfi()`, `prcmu_copy_gic_settings()`, and `ux500_pm_init()`.
- Dependencies/integration: depends on mapped PRCMU registers and GIC distributor base; `ux500_pm_init()` is called from IRQ init in `cpu-db8500.c`.
- Risks/study notes: comments explicitly note coupling semantics and pending-vs-enabled checks; suspend implementation is only `cpu_do_idle()`, so deeper states are elsewhere or absent.
