# Research: sources/bpf-next/arch/arm/mach-versatile/integrator.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/integrator.c`
- Purpose: common Integrator helpers for core-module register access and low-memory reservation.
- Important symbols: `cm_base`, `cm_get()`, `cm_control()`, `cm_clear_irqs()`, `cm_init()` mapping the core-module node, and `integrator_reserve()` reserving low memory up to `swapper_pg_dir`.
- Dependencies/integration: consumed by AP/CP machine files and relies on DT-compatible `"arm,core-module-integrator"`.
- Risks/study notes: `cm_init()` logs critical errors but does not panic; low-memory reservation is a workaround for DMA assumptions, not a generic allocator policy.
