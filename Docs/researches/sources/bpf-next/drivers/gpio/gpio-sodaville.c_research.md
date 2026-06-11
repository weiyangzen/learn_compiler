# Research: sources/bpf-next/drivers/gpio/gpio-sodaville.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sodaville.c`
- Purpose: Intel Sodaville public GPIO driver built as a PCI builtin, with generic-chip data paths and a legacy irqdomain/generic-chip interrupt block.
- Important symbols/config: public GPIO count `12`, registers `GPOUTR/GPOER/GPINR` and interrupt registers `GPSTR/GPIT1R0/GPIO_INT/GPIT1R1`, `sdv_register_irqsupport()`.
- Dependencies/integration: PCI BAR0 MMIO, optional DT property `intel,muxctl`, parent shared PCI IRQ, legacy IRQ descriptors allocated with `devm_irq_alloc_descs()`.
- Risks: IRQ type support is level-only (`LEVEL_HIGH/LOW`); uses legacy IRQ domain APIs; interrupt handler relies on `GPSTR & GPIO_INT`.
- Study notes: generic-chip handles direction/data, while the custom irq chip uses `irq_gc_eoi` and separate type registers split across GPIO 0-7 and 8-11.
