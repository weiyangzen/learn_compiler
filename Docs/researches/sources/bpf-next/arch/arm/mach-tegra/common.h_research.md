# Research: sources/bpf-next/arch/arm/mach-tegra/common.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/common.h`
- Purpose: shared Tegra SMP/hotplug declarations.
- Important symbols: extern `tegra_smp_ops`, `tegra_cpu_kill()`, `tegra_cpu_die()`.
- Dependencies/integration: included by `tegra.c`, `platsmp.c`, `hotplug.c`.
- Risks/study notes: hides runtime chip-specific dispatch behind common hooks.
