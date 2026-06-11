# Research: sources/bpf-next/arch/hexagon/kernel/irq_cpu.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/irq_cpu.c`
Purpose: first-level interrupt-controller glue on top of VM interrupt operations. Key items: `mask_irq`, `unmask_irq`, `eoi_irq`, dummy `set_wake`, `hexagon_irq_chip`, and `init_IRQ()` registering `handle_fasteoi_irq` for `HEXAGON_CPUINTS`. Dependencies/integration: uses VM interrupt ops like `__vmintop_locdis/locen/globen`; platform-specific second-level controllers are expected to cascade into these IRQs. Risks/study: wake support is knowingly bogus to satisfy a serial driver workaround.
