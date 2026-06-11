# Research: sources/bpf-next/drivers/power/supply/ab8500_charger.c

Source group: `group-003101-38d7c5a3e186`
Grouped report: `Docs/researches/groups/group-003101-38d7c5a3e186_research.md`

## `sources/bpf-next/drivers/power/supply/ab8500_charger.c`
Purpose: AB8500/AB8505 charger-management driver exposing separate AC and USB `power_supply` devices, programming charger registers, handling charger/USB detection, watchdogs, thermals, and component orchestration with fuel-gauge / battery-temp / charge-algorithm subdrivers.

Important symbols/configuration:
- `struct ab8500_charger` is the core state holder: charger presence/online state, ADC channels, event flags, USB-state tracking, work items, notifier, regulator, and component/master wiring.
- Power-supply descriptors: `ab8500_ac_chg_desc`, `ab8500_usb_chg_desc`; exported properties include health/present/online/current/voltage and USB collapse status via `POWER_SUPPLY_PROP_CURRENT_AVG`.
- Register/value translation tables: `ab8500_charger_voltage_map`, `ab8500_charge_input_curr_map`, `ab8500_charge_output_curr_map`, with helpers `ab8500_voltage_to_regval()`, `ab8500_current_to_regval()`, `ab8500_vbus_in_curr_to_regval()`.
- Enable paths: `ab8500_charger_ac_en()` and `ab8500_charger_usb_en()` set target voltage/current, input current, overshoot bits, LED, regulator, and online flags.
- USB classification: `ab8500_charger_detect_usb_type()`, `ab8500_charger_read_usb_type()`, `ab8500_charger_max_usb_curr()` translate PHY/AB8500 link status into safe current limits.
- Async control is mostly workqueue-driven: detection, watchdog kicking, VBAT rechecks, HW-failure polling, thermal checks, USB state changes, and collapse recovery.
- DT/config inputs visible here: `autopower_cfg` boolean, ADC channel names, `vddadc` regulator, and battery-management data loaded through `ab8500_bm_of_probe()`.

Dependencies:
- ABX500 MFD/register API: `abx500_get/set/mask_and_set_register_interruptible()`.
- Power-supply core and `struct ux500_charger` callbacks from local AB8500 battery-management stack.
- IIO channels for charger voltage/current sensing.
- USB PHY notifier (`usb_get_phy`, `usb_register_notifier`) for host-enumeration current updates.
- Component framework: binds to `ab8500_fg_driver`, `ab8500_btemp_driver`, `ab8500_chargalg_driver`.

Integration role:
- Acts as the charger-facing half of the AB8500 battery-management subsystem.
- Supplies charger status/current/voltage to userspace and to sibling battery-management components through power-supply relationships and component master binding.
- Coordinates startup/shutdown ordering: initializes charger hardware, registers PSYs/IRQs, then binds subcomponents.

Risks:
- Heavy statefulness across many delayed works and IRQs; races around connect/disconnect, suspend, and current stepping are a primary maintenance hazard.
- Chip-revision conditionals (`is_ab8500()`, `is_ab8500_1p1_or_earlier()`, `is_ab8505()`) materially change behavior; regressions can be chip-specific.
- Current stepping/wakelock-style mutex patterns are subtle; suspend returns `-EAGAIN` if stepping is active.
- Some flows intentionally work around hardware bugs or invalid chargers by forcing states; easy to misread as redundant logic.

Study notes:
- Read in layers: register maps and tables first, then AC/USB enable paths, then USB-type detection, then IRQ→workqueue pipelines, then probe/bind lifecycle.
- The driver uses `power_supply_changed()` as its main outward signaling primitive; many “state transitions” are only visible through those notifications.
- `ab8500_charger_usb_notifier_call()` documents a known PHY/API mismatch: current arrives in mA and state is inferred heuristically.
