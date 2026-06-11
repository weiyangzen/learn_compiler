# Research: sources/bpf-next/drivers/gpio/gpio-mb86s7x.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mb86s7x.c`
- Purpose: Simple 32-line GPIO driver for Fujitsu MB86S7x, with request/free also switching pin mux between GPIO and alternate function.
- Important symbols/configuration: register macros `PDR/DDR/PFR`; `struct mb86s70_gpio_chip`; per-pin operations manipulate one of four 8-bit slices packed into 32-bit registers.
- Dependencies/integration: platform driver with OF and ACPI IDs; MMIO via `devm_platform_ioremap_resource()`; optional clock enable; ACPI interrupt hookup via `acpi_gpiochip_request_interrupts()`.
- Risks/study notes: `to_irq()` linearly scans platform IRQs and matches `irq_get_irq_data(irq)->hwirq`; register values are read as `u32` but stored in `unsigned char`, which works only because each register uses the low 8 bits for the bank.
