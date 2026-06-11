# Research: sources/bpf-next/drivers/gpio/gpio-htc-egpio.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-htc-egpio.c`
- Purpose: GPIO/IRQ expander driver for HTC board CPLD EGPIO blocks with platform-data-defined register layout and line direction.
- Important symbols/configuration: `struct egpio_info` captures bus width, register width, IRQ ack semantics, chained IRQ, and per-chip metadata; `egpio_bit()`/`egpio_pos()` translate logical offsets into packed register positions; output values are cached in software and restored on resume.
- Dependencies/integration: platform-data-driven driver via `struct htc_egpio_platform_data`; directly registers multiple `gpio_chip` instances; IRQ support is legacy-style with `irq_start`, `irq_set_chip_and_handler()`, and chained parent IRQ.
- Risks/study notes: probe does not check `gpiochip_add_data()` return value; interrupt masking is software-only (`irqs_enabled`) because hardware apparently cannot mask proactively; correctness depends heavily on platform data for bus width, reg width, initial values, and IRQ numbering.
