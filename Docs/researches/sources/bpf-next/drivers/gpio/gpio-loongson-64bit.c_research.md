# Research: sources/bpf-next/drivers/gpio/gpio-loongson-64bit.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-loongson-64bit.c`
- Purpose: multi-variant Loongson 64-bit GPIO driver covering both bit-control and byte-control register layouts, with optional interrupt support.
- Important symbols/configuration: variant behavior lives in `struct loongson_gpio_chip_data`; `BIT_CTRL_MODE` uses generic-chip helpers, `BYTE_CTRL_MODE` uses explicit per-pin byte accesses; `loongson_gpio_to_irq()` directly enables hardware interrupt for a line before returning a platform IRQ; LS2K0300 has a dedicated chained irq handler and irqchip.
- Dependencies/integration: OF and ACPI platform driver with many variant match entries; optional reset control is deasserted in probe; IRQ setup pulls one or more platform IRQs depending on variant metadata.
- Risks/study notes: `to_irq()` has side effects by enabling interrupts; some variants expose `inten_offset` without a child irqchip and depend on platform IRQ-per-pin wiring; LS2K0300 handler explicitly works around false status bits by checking enable bits too.
