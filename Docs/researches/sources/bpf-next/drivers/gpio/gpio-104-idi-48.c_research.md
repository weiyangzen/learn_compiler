# Research: sources/bpf-next/drivers/gpio/gpio-104-idi-48.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-104-idi-48.c`
- Purpose: ISA input-only GPIO driver for ACCES 104-IDI-48 variants, exporting 48 lines and a regmap-backed IRQ domain; resources again come from `base[]` and `irq[]` module parameters.
- Important symbols/config: `idi_48_reg_mask_xlate()` maps logical GPIO offsets into the board’s non-linear register layout; regmap is read-mostly with write-prohibited data range and `IDI48_IRQ_STATUS` marked precious; every GPIO gets a `regmap_irq`, but masks are shared per 8-bit register via `BIT((_id) / 8)`.
- Dependencies/integration/risk/study notes: integrates through `gpio_regmap` plus `devm_regmap_add_irq_chip`; IRQ support is `IRQ_TYPE_EDGE_BOTH` only in this file; study the offset translation carefully because logical numbering does not match physical register order.
