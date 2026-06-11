# Research: sources/bpf-next/drivers/irqchip/irq-renesas-rza1.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-renesas-rza1.c`
- Purpose: Hierarchical Renesas RZ/A1 IRQC driver translating 8 local IRQ lines into parent GIC interrupts defined by `interrupt-map`.
- Important symbols: `rza1_irqc_eoi()` conditionally clears `IRQRR`; `rza1_irqc_set_type()` programs 2-bit sense fields in `ICR1`; `rza1_irqc_parse_map()` walks `interrupt-map` entries and caches parent arguments per local line; `rza1_irqc_alloc()` forwards allocation to the parent domain using the cached spec.
- Dependencies/config: OF `interrupt-map` parsing helpers, hierarchical irqdomain, parent GIC SPI wiring, local MMIO sense/pending registers.
- Integration role: acts as a thin local trigger/pending block in front of GIC interrupts, with the actual parent mapping fully supplied by DT.
- Risks: probe fails if `interrupt-map` ordering does not exactly match local IRQ indices; `map[hwirq]` is assumed populated for every alloc; EOI clears only when the request register bit is still set.
- Study notes: this is a good reference for controllers whose parent routing is described entirely by `interrupt-map` rather than computed in-driver.
