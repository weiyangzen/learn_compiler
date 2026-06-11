# Research: sources/bpf-next/drivers/irqchip/irq-aspeed-i2c-ic.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-aspeed-i2c-ic.c`
- Purpose: simple chained irqchip that demultiplexes one Aspeed I2C-controller interrupt into per-bus child IRQs.
- Important symbols: `struct aspeed_i2c_ic`, `aspeed_i2c_ic_irq_handler()`, `aspeed_i2c_ic_map_irq_domain()`.
- Dependencies/integration: DT-probed, one parent IRQ, one MMIO status register, linear domain of `ASPEED_I2C_IC_NUM_BUS` child interrupts, dummy irq chip.
- Behavior notes: handler reads a bitmask of bus interrupt status and dispatches each set bit as a simple child IRQ.
- Risks/study notes: masking/acking is delegated to upstream I2C block logic rather than this irqchip; this driver is purely a demux layer.
