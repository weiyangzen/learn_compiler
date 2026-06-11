# Research: sources/bpf-next/drivers/irqchip/irq-renesas-rzg2l.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-renesas-rzg2l.c`
- Purpose: Renesas RZ/G2L/RZ/Five IRQC driver covering NMI, dedicated IRQ pins, and TINT GPIO-backed interrupts, including shared-line multiplexing on some variants.
- Important symbols: `struct rzg2l_hw_info` describes variant geometry and optional TINT lookup table; separate chips exist for NMI/IRQ/TINT and for RZ/Five-specific local mask registers; `rzg2l_irqc_shared_irq_alloc()/free()` manage shared IRQ/TINT slots via `INTTSEL`; syscore suspend/resume caches `NITSR/IITSR/INTTSEL/TITSR`.
- Dependencies/config: hierarchical irqdomain, runtime PM, reset control, syscore restore, parent interrupt specs parsed from the DT `interrupts` property, optional GPIOINT→TINT lookup table.
- Integration role: local controller normalizes edge/level behavior, selects GPIO TINT sources in `TSSR`, and forwards each logical IRQ to a parent interrupt described by cached `fwspec[]`.
- Risks: global singleton `rzg2l_irqc_data` means one active controller instance is assumed; TINT hwirq encoding packs GPIOINT in upper bits of the fwspec cell and must match child drivers; shared IRQ bookkeeping errors would misroute interrupts.
- Study notes: this driver is the richest Renesas example here; separate the problem into three parts: local type registers, shared-slot arbitration, and hierarchical parent forwarding.
