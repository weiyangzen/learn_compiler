# Research: sources/bpf-next/drivers/extcon/extcon-max77693.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-max77693.c`
- Purpose: feature-rich MUIC/extcon driver for MAX77693, including docks, MHL, jig modes, charger classes, and dock button input events.
- Important symbols: `struct max77693_muic_info`, `muic_irqs[]`, `max77693_muic_adc_handler()` / `_chg_handler()`, the special `ADC_GND` sub-decoder that combines ADC/VBVOLT/ADCLOW/ADC1K bits, and `dock` input device registration for media keys.
- Integration/deps: MAX77693 parent device and MUIC regmap/regmap IRQ domain, extcon, input subsystem, optional platform init register tables, and delayed initial detection after boot.
- Risks/study notes: this is the densest state machine in the subset and mixes transport role routing with dock UX. Like the MAX14577 driver, it uses plain delayed work (`wq_detcable`) without a visible remove/cancel path. Many behaviors depend on platform data overrides for initial MUIC register writes and USB/UART path defaults.
