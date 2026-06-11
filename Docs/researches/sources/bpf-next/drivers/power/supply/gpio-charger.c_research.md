# Research: sources/bpf-next/drivers/power/supply/gpio-charger.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/gpio-charger.c`
- Generic charger driver for hardware that only exposes online/charging/current-limit state through GPIOs, with optional writable current-limit selection via a GPIO array and mapping table.
- Key symbols are `struct gpio_charger`, `init_charge_current_limit()`, `set_charge_current_limit()`, and `gpio_charger_get_type()`: probe conditionally exposes `ONLINE`, `STATUS`, and/or `CONSTANT_CHARGE_CURRENT_MAX` depending on what GPIOs and firmware properties exist.
- Integration supports platform data or firmware properties, optional wakeup/IRQ on the online GPIO, optional `charge-status` GPIO, and a descending `charge-current-limit-mapping`; risks include a shared static property array modified at probe time, suspend wakeup only tracking the main online IRQ rather than the charge-status IRQ, and `gpio_charger_get_type()` warning with an invalid/undefined string if the property read fails.
