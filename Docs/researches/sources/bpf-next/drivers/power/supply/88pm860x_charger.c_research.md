# Research: sources/bpf-next/drivers/power/supply/88pm860x_charger.c

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/88pm860x_charger.c`
- Purpose: charger-side driver for 88PM860x, implementing a small charging FSM around PM8607/PM8606 registers and exporting a USB power-supply device.
- Important symbols: `struct pm860x_charger_info` tracks online/present/allowed state and seven IRQ lines; `set_charging_fsm()` switches among `FSM_INIT`, `FSM_DISCHARGE`, `FSM_PRECHARGE`, `FSM_FASTCHARGE`; `start_precharge()`, `start_fastcharge()`, `stop_charge()` perform concrete register programming.
- Dependencies/configuration: depends on `CHARGER_88PM860X`, which itself depends on `BATTERY_88PM860X`; uses the battery PSU named `"battery-monitor"` via `power_supply_get_by_name()`, plus dual I2C clients for PM8607 and companion PM8606.
- Integration role: registers PSU `"usb"` and reacts to PMIC IRQs for charger detect, temperature, voltage thresholds, charge done, and faults. It notifies the battery driver on full charge by setting `POWER_SUPPLY_PROP_CHARGE_FULL`.
- Risks: IRQ collection and registration are fragile: probe compacts valid IRQs into `info->irq[]`, but later requests all `ARRAY_SIZE(info->irq)` entries instead of `info->irq_nums`, so missing IRQs can turn into requests for zero/uninitialized slots and descriptor ordering can drift from actual resources. Control flow also relies on global PSU name lookup rather than direct linkage.
- Study notes: the FSM is voltage-threshold based, not a generic charge framework. `allowed` is the central gate bit, driven by USB presence, battery temperature, and exception/vchg handlers.
