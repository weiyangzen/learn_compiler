# Research: sources/bpf-next/drivers/power/supply/bq2415x_charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq2415x_charger.c`
- Purpose: legacy TI bq2415x-family I2C charger driver that exposes a USB power-supply device plus a large custom sysfs surface for mode control, raw register access, current/voltage tuning, timer reset, and status/fault inspection.
- Important symbols/config: register/bit macros for 5 chip registers; `enum bq2415x_command` centralizes register operations behind `bq2415x_exec_command()`; `struct bq2415x_device` stores platform/firmware defaults, automode/autotimer state, notifier linkage, and delayed work. Device properties read at probe are `ti,current-limit`, `ti,weak-battery-voltage`, `ti,battery-regulation-voltage`, `ti,charge-current`, `ti,termination-current`, `ti,resistor-sense`, and optional `ti,usb-charger-detection`.
- Dependencies: raw `i2c_transfer()` helpers with global mutexes, power-supply class, OF/ACPI/property APIs, notifier chain, delayed work, sysfs attribute groups, IDR-based instance numbering.
- Integration role: probe resets chip, registers a `POWER_SUPPLY_TYPE_USB`, applies defaults, optionally subscribes to another power-supply’s `CURRENT_MAX` changes to derive `reported_mode`, then periodically resets the hardware timer and mirrors charger/fault state into the power-supply core.
- Risks: probe requires all listed firmware properties when using OF/ACPI, so omitted optional-looking settings actually fail probe; global I2C/timer mutexes serialize all instances; many sysfs knobs bypass normal policy and can write raw registers; `bq2415x_detect_chip()`/revision logic relies on I2C address + part-number bits and preserves predeclared chip identity only for some variants.
- Study notes: trace `bq2415x_set_mode()` and `bq2415x_timer_work()` together, because automode, periodic watchdog reset, charge-status change reporting, and fatal fault shutdown all converge there. The driver is more of a board-policy shim than a minimal charger-status provider.
