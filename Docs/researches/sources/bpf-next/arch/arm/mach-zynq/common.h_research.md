# Research: sources/bpf-next/arch/arm/mach-zynq/common.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/common.h`
- Purpose: common declarations and inline PM helper for Zynq machine files.
- Important symbols: SLCR accessors, SMP trampoline symbols, `zynq_cpun_start()`, `zynq_smp_ops`, `zynq_scu_base`, `zynq_pm_late_init()`, and inline `zynq_core_pm_init()` that sets A9 clock-gating bits.
- Dependencies/integration: included by `common.c`, `platsmp.c`, `pm.c`, `slcr.c`.
- Risks/study notes: `zynq_core_pm_init()` is raw inline assembly, so callers must use it in the expected CPU context.
