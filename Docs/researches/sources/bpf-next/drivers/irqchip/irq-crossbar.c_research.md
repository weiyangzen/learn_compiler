# Research: sources/bpf-next/drivers/irqchip/irq-crossbar.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-crossbar.c`
- Purpose: TI IRQ crossbar allocator that dynamically routes many source interrupts onto a smaller set of GIC SPIs.
- Important symbols: `crossbar_device` holds `irq_map`, register offsets, maximum sources/IRQs, and a width-specific register write callback. Special map states are `IRQ_FREE`, `IRQ_RESERVED`, and `IRQ_SKIP`.
- Allocation flow: `crossbar_domain_alloc()` validates a GIC-style fwspec, then for each requested source finds a free crossbar output, allocates the parent SPI in the GIC domain, writes the selected source into hardware, and exposes `crossbar_chip` as a hierarchical child.
- DT/config: requires `ti,max-crossbar-sources`, `ti,max-irqs`, `ti,reg-size`; optional `ti,irqs-reserved`, `ti,irqs-skip`, and `ti,irqs-safe-map`. Register offsets are computed nonlinearly because reserved outputs occupy no register slot.
- Integration: initialized only with a parent irqdomain present, then creates a hierarchical domain over that parent.
- Risks/study notes: `crossbar_domain_free()` resets hardware to `safe_map` immediately without refcounting shared users; allocator searches outputs from high to low; global singleton `cb` means only one crossbar instance is supported here.
