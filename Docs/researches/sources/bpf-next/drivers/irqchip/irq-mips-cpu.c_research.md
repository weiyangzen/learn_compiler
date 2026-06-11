# Research: sources/bpf-next/drivers/irqchip/irq-mips-cpu.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mips-cpu.c`
- Purpose: base MIPS CPU interrupt controller and optional software-IPI domain for MIPS MT systems.
- Important symbols: `mips_cpu_irq_controller`, `mips_mt_cpu_irq_controller`, `plat_irq_dispatch()`, `mips_cpu_intc_map()`, `mips_cpu_ipi_alloc()`, `mips_cpu_register_ipi_domain()`, `__mips_cpu_irq_init()`.
- Dependencies/integration: directly manipulates CP0 status/cause, creates legacy IRQ domain for 8 CPU interrupt sources, optionally hierarchical IPI domain on top.
- Risks: IPI allocator only has two software interrupt lines; parent and child domain both get chip/hwirq installed in `mips_cpu_ipi_alloc()`, so assumptions about shared virq layout are tight; no explicit free rollback in partial alloc failures.
- Study notes: root dispatch chooses `ipi_domain` for IRQs `<2` only when `CONFIG_GENERIC_IRQ_IPI` is enabled, otherwise all lines use the base CPU domain.
