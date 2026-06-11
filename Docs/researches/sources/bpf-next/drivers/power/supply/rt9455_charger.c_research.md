# Research: sources/bpf-next/drivers/power/supply/rt9455_charger.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/rt9455_charger.c`
- Purpose: full RT9455 charger driver with register-field abstraction, `power_supply` export, USB-phy-driven charge/boost mode transitions, IRQ fault handling, and software-enforced charging timeout.
- Important symbols/config: `enum rt9455_fields` plus `rt9455_reg_fields[]` define the whole register ABI; lookup tables (`rt9455_ichrg_values`, `rt9455_voreg_values`, `rt9455_mivr_values`, etc.) convert register selectors to physical units; `rt9455_hw_init()` applies device-specific policy from firmware properties.
- Dependencies/integration: I2C/regmap/regmap-field stack, optional USB PHY notifier, DT or ACPI properties (`richtek,*`), threaded IRQ handling, and several deferrable delayed works (`pwr_rdy_work`, `max_charging_time_work`, `batt_presence_work`).
- Risks: hardware safety timer is explicitly disabled and replaced with `max_charging_time_work`, so timeout protection depends on the driver/workqueue running; health reporting inspects IRQ/status registers rather than a separate latched fault model, so understanding clear-on-read/latch semantics in the chip matters; battery-absence handling dynamically masks/unmasks interrupts and reschedules polling work, which is easy to regress.
- Study notes: read probe in three layers: property discovery, optional USB PHY hookup, then `rt9455_hw_init()`. The IRQ path is the core behavioral logic, especially the way CHRVPI is deferred into `pwr_rdy_work` to distinguish plug/unplug after status settles.
