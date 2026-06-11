# Research: sources/bpf-next/arch/arm/mach-imx/tzic.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/tzic.c`
- TrustZone Interrupt Controller irqchip implementation. It initializes the controller from DT, creates a legacy IRQ domain for 128 interrupts, installs generic irq chips for 32-IRQ banks, provides IRQ/FIQ split support when enabled, and exposes `tzic_enable_wake()` for low-power entry synchronization.
- Dependencies: irqdomain/generic-chip core, `common.h` MMIO wrappers, optional `CONFIG_FIQ` and `CONFIG_PM`. Risks/study notes: it uses fixed bank count and legacy IRQ allocation; `tzic_enable_wake()` is a functional dependency for deeper i.MX5 low-power states.
