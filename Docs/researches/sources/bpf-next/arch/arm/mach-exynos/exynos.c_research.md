# Research: sources/bpf-next/arch/arm/mach-exynos/exynos.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/exynos.c`
- Purpose: top-level Exynos DT machine descriptor; wires early IO mapping, IRQ init, machine init, PM init, DT compatibility, and memory-node fixup into `DT_MACHINE_START(EXYNOS_DT, ...)`.
- Important symbols: `exynos_sysram_init()`, `exynos_init_io()`, `exynos_init_irq()`, `exynos_dt_machine_init()`, `exynos_set_delayed_reset_assertion()`, globals `sysram_base_addr/sysram_ns_base_addr/sysram_base_phys`, CPU ID/revision accessors.
- Dependencies/integration/risk: depends on DT nodes for chipid, sysram, PMU and on helpers from `common.h`; cpuidle registration is gated by SoC/machine compatibility checks; early flat-DT chipid mapping and hard-coded compat lists are fragile if DT bindings or board strings diverge.
