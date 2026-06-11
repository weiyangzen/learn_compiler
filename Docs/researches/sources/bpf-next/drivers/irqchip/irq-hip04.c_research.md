# Research: sources/bpf-next/drivers/irqchip/irq-hip04.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-hip04.c`
- Purpose: HiSilicon HIP04 interrupt controller, structurally GIC-like but with its own CPU-target encoding and bring-up path.
- Important symbols: singleton `hip04_data`, `hip04_irq_chip`, `hip04_handle_irq()`, `hip04_irq_set_affinity()`, and the legacy domain/xlate logic.
- Dependencies/integration: reuses generic GIC helper routines from `irq-gic-common.h` for distributor/cpu configuration, but owns its own MMIO access patterns and SMP targeting.
- Risks/study notes: global singleton design and legacy IRQ descriptor allocation mean little dynamic isolation; affinity uses 16-bit target fields, unlike standard GIC byte routing. Study the custom `GIC_DIST_TARGET` packing and the `hip04_cpu_map` logic if you need CPU routing details.
