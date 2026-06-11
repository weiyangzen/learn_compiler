# Research: sources/bpf-next/drivers/power/supply/lt3651-charger.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/lt3651-charger.c`
- Purpose: very small GPIO-backed charger status driver for LT3651-class chargers, exporting online/status/health only.
- Important symbols/config: `lt3651_charger_get_property()` interprets `acpr`, `fault`, and `chrg` GPIOs; `lt3651_charger_irq()` simply emits `power_supply_changed()` on GPIO edge-triggered interrupts.
- Dependencies/integration: platform driver using GPIO descriptors `"lltc,acpr"` plus optional `"lltc,fault"` and `"lltc,chrg"`; registers one `POWER_SUPPLY_TYPE_MAINS` device named from `pdev->dev.of_node->name`.
- Risks/study notes: probe assumes an OF node exists when assigning the power-supply name; semantics depend entirely on board-level GPIO polarity; if IRQs are unavailable the interface becomes poll-only via sysfs.
