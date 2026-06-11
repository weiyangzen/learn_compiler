# Research: sources/bpf-next/drivers/irqchip/irq-clps711x.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-clps711x.c`
- Purpose: legacy CLPS711X interrupt controller driver using a legacy irqdomain and fixed SoC-specific IRQ metadata table.
- Important symbols: `clps711x_irqs[]` describes which hwirqs exist, whether they are FIQ-only, and which EOI register clears them; singleton `clps711x_intc`.
- Core flow: root handler repeatedly checks masked pending bits in status banks 0 and 1, dispatching the highest set bit (`fls`) from each. Mask/unmask update 16-bit bank mask registers; `clps711x_intc_eoi()` writes zero to the IRQ’s dedicated EOI address.
- Mapping policy: `clps711x_intc_irq_map()` chooses `handle_bad_irq` for FIQ-designated lines, `handle_fasteoi_irq` when an EOI register exists, otherwise level handling. It also clears pending state during mapping.
- Integration: `_clps711x_intc_init()` maps MMIO, masks all interrupts, allocates descriptors explicitly, creates a legacy domain, sets it as default, and installs the root handler.
- Risks/study notes: driver hardcodes descriptor allocation starting at Linux IRQ 0; only the first two status banks are scanned in the handler even though three status/mask windows are stored; FIQ support is intentionally excluded from normal IRQ dispatch.
