# Research: sources/bpf-next/drivers/gpio/gpio-zynq.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-zynq.c`
- Purpose: full-featured GPIO + IRQ + PM driver for Xilinx Zynq, ZynqMP, Versal, and PMC GPIO blocks with per-platform bank geometry.
- Important symbols/config: `struct zynq_platform_data` encodes bank ranges and quirks (`ZYNQ_GPIO_QUIRK_IS_ZYNQ`, `GPIO_QUIRK_DATA_RO_BUG`, `GPIO_QUIRK_VERSAL`); masked data writes use `DATA_LSW/MSW`; IRQ type is programmed with `INTTYPE`, `INTPOL`, `INTANY`.
- Dependencies: platform MMIO, clock, runtime PM, chained parent IRQ, OF match data, gpiolib IRQ resource hooks.
- Integration role: probe selects platform definition from firmware match, maps registers, gets clock/IRQ, disables all bank interrupts, sets up a gpiochip plus irqchip, enables wake capability, and relies on runtime PM for request/free and system suspend.
- Risks/study notes: the “data_ro bug” quirk changes which data register is trusted on certain banks/platforms; bank iteration for Versal/PMC deliberately skips unused bank indices; separate immutable edge and level irqchips are swapped at runtime by `zynq_gpio_set_irq_type()`.
