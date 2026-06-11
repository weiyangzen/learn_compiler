# Research: sources/bpf-next/arch/arm/mach-tegra/irq.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/irq.c`
- Purpose: Tegra IRQ integration helpers, notably SGI-pending checks and Tegra114 GIC CPU-PM notifier setup.
- Important symbols: `tegra_pending_sgi()` inspects `GIC_DIST_PENDING_SET`; `tegra_gic_notifier()` tweaks `GIC_CPU_CTRL` on `CPU_PM_ENTER`; `tegra_init_irq()` warns about outdated DT if ICTLR nodes are missing.
- Dependencies/integration: uses static `IO_ADDRESS()` for GIC dist access and OF lookup/iomap for Tegra114 CPU interface mapping.
- Risks/study notes: suspend/resume support depends on the DT containing expected ICTLR/GIC nodes; CPU-PM registration only exists for sleep-enabled builds.
