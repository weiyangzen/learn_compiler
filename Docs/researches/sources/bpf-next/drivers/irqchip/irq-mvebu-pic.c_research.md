# Research: sources/bpf-next/drivers/irqchip/irq-mvebu-pic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mvebu-pic.c`
- Purpose: Armada 7K/8K PIC, a per-CPU cascade controller with 32 local interrupts behind one percpu parent IRQ.
- Important symbols: `struct mvebu_pic`, `mvebu_pic_reset()`, chip ops `eoi/mask/unmask`, `mvebu_pic_handle_cascade_irq()`, `mvebu_pic_enable_percpu_irq()`, probe/remove.
- Dependencies/integration: platform driver, linear domain with percpu-devid IRQs, on_each_cpu setup to reset and enable the shared parent IRQ on every CPU.
- Risks: parent IRQ handling is percpu and requires symmetric enable/disable on all CPUs; domain uses simple onecell xlate with no trigger configuration; no explicit locking around MMIO mask/cause updates.
- Study notes: unlike MSI-oriented Marvell blocks, this is a classic per-CPU second-level PIC.
