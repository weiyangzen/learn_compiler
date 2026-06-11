# Research: sources/bpf-next/drivers/irqchip/irq-renesas-rzv2h.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-renesas-rzv2h.c`
- Purpose: Renesas RZ/V2H(P)/RZV2N ICU driver for NMI, IRQ, TINT, software CA55 interrupts, and error interrupt handling, plus DMA request registration.
- Important symbols: `rzv2h_tint_set_type()` programs both TSSR source select and TITSR trigger mode with variant-specific field widths and optional TSSEL LUT; `rzv2h_icu_swint_set_irqchip_state()` and `rzv2h_icu_swpe_set_irqchip_state()` synthesize software interrupts; `rzv2h_icu_error_irq()` drains bus/ECC/IP error status blocks; syscore save/restore caches only type-related registers.
- Dependencies/config: hierarchical irqdomain, runtime PM, reset control, variant `rzv2h_hw_info`, optional `CONFIG_GENERIC_IRQ_INJECTION`, parent interrupts parsed into `fwspec[]`.
- Integration role: this is both an irqchip and a service block: it handles normal external interrupts, GPIO-derived TINTs, software interrupt injection for CA55, pseudo error generation, and exported DMA route programming.
- Risks: global singleton `rzv2h_icu_data` again implies single-instance assumptions; TINT hwirq encoding packs source index in upper bits; setup creates internal IRQ mappings and requests handlers during probe, so probe-order/runtime failures affect built-in maintenance interrupts too.
- Study notes: split analysis by source class. The error and software-interrupt paths are distinct from the ordinary external IRQ/TINT flow.
