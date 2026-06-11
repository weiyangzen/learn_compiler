# Research: sources/bpf-next/drivers/irqchip/irq-pic32-evic.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-pic32-evic.c`
- Purpose: PIC32 EVIC interrupt controller driver with separate level and edge chip types and DT-driven trigger selection.
- Important symbols: `struct evic_chip_data` caches per-hwirq types and DT-listed external IRQs; `pic32_irq_domain_xlate()` records trigger type from DT; `pic32_irq_domain_map()` selects alternate chip/handler for edge IRQs; `pic32_set_type_edge()` only allows edge polarity changes on designated external IRQs.
- Dependencies/config: relies on generic-chip domains, PIC32 `SET/CLR` register conventions from `platform_data/pic32.h`, optional MIPS dispatch via `plat_irq_dispatch()`, and DT property `microchip,external-irqs`.
- Integration role: becomes the default IRQ domain for PIC32, clears/masks hardware on map, sets default priority, and exposes board hook `board_bind_eic_interrupt`.
- Risks: trigger configuration is effectively DT-only because xlate stores the type before mapping; `irq_types` is sized by `NR_IRQS`, so architecture assumptions matter; only external IRQs support programmable rising/falling polarity.
- Study notes: important distinction is between EVIC “persistent/non-persistent” hardware behavior and Linux level/edge flow handlers; read the `irq_setup_alt_chip()` use closely.
