# Research: sources/bpf-next/drivers/power/supply/max77705_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max77705_charger.c`
Purpose: charger driver for MAX77705 using an 8-bit I2C regmap plus a large set of `regmap_field`s described in an external header, exporting a USB power-supply interface with limited writable controls. `struct max77705_charger_data` is not defined here but clearly carries the regmap, `rfield[]`, workqueue, battery info, and `power_supply`; probe allocates fields, installs a regmap IRQ chip, creates work for CHGIN updates, initializes hardware defaults, and enables charging. Key logic includes `max77705_charger_initialize()` for protected-register programming, `max77705_get_*()` helpers for status/health/current/float-voltage, and IRQ handlers for AICL current reduction and CHGIN notifications. Integration role is both charger control and event propagation: it reacts to PMIC IRQs and calls `power_supply_changed()`.

Risks/study notes: several `regmap_read()`/`regmap_field_read()` calls ignore return codes in getters, so transient bus errors can yield stale or zero-valued interpretations. `POWER_SUPPLY_PROP_STATUS` returns `POWER_SUPPLY_CHARGE_TYPE_NONE` when charging is disabled, which looks type-mismatched and is worth checking.
