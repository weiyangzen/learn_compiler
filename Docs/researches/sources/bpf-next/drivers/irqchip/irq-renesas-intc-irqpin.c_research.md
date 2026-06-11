# Research: sources/bpf-next/drivers/irqchip/irq-renesas-intc-irqpin.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-renesas-intc-irqpin.c`
- Purpose: Renesas external IRQ pin driver supporting up to 8 inputs, optional shared parent IRQs, per-pin sense programming, and wake handling.
- Important symbols: `struct intc_irqpin_priv` stores per-register accessors, per-pin metadata, and runtime mode flags; `intc_irqpin_read_modify_write()` serializes shared register updates; `intc_irqpin_irq_handler()`/`shared_irq_handler()` demux SOURCE bits; `intc_irqpin_irq_set_type()` maps Linux trigger types through `intc_irqpin_sense`.
- Dependencies/config: platform resources for multiple register banks, optional `sense-bitfield-width` and `control-parent` DT properties, runtime PM, simple irqdomain, and per-SoC config for IRLM mode.
- Integration role: sits below already-routed low-level IRQs, programs pin sense/mask/priority registers, then exposes a child irqdomain of logical external IRQs.
- Risks: behavior changes significantly between individual and shared parent IRQ modes; `control-parent` force-masks the upstream controller and assumes 1:1 non-shared mapping; register widths may be 8 or 32 bits, so wrong resources would corrupt bit numbering.
- Study notes: good file to study demux design tradeoffs when hardware can present either one IRQ per pin or many pins over one shared parent.
