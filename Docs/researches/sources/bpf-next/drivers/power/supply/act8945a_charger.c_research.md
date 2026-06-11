# Research: sources/bpf-next/drivers/power/supply/act8945a_charger.c

Source group: `group-003101-38d7c5a3e186`
Grouped report: `Docs/researches/groups/group-003101-38d7c5a3e186_research.md`

## `sources/bpf-next/drivers/power/supply/act8945a_charger.c`
Purpose: Charger-status driver for the Active-semi ACT8945A PMIC, exposing charger/battery state derived from charger status/state/config registers plus two GPIOs.

Important symbols/configuration:
- Register definitions for `ACT8945A_APCH_CFG/STATUS/CTRL/STATE` and bitfields drive the entire implementation.
- `struct act8945a_charger` stores PSY descriptor/runtime state, regmap, a work item, and optional GPIOs:
  - `lbo_gpio` for low-battery output
  - `chglev_gpio` for charge-current-level selection.
- Property helpers:
  - `act8945a_get_charger_state()`
  - `act8945a_get_charge_type()`
  - `act8945a_get_battery_health()`
  - `act8945a_get_capacity_level()`
  - `act8945a_get_current_max()`
- `act8945a_charger_config()` reads DT properties to program OVP threshold and timeout fields while preserving `APCH_CFG_SUSCHG`.
- Dynamic `power_supply_desc.type` is updated by `act8945a_set_supply_type()` to `MAINS`, `USB`, or `BATTERY` based on charger state.

Dependencies:
- Parent-provided `regmap`.
- Optional GPIO descriptors and IRQs for low-battery/current-level changes.
- DT properties:
  - `active-semi,input-voltage-threshold-microvolt`
  - `active-semi,precondition-timeout`
  - `active-semi,total-timeout`
  - GPIOs `active-semi,lbo` and `active-semi,chglev`.

Integration role:
- Exposes a single PSY representing charger/battery-source behavior of the ACT8945A.
- Responds to PMIC IRQ plus optional GPIO IRQs by scheduling `act8945a_work()` and emitting `power_supply_changed()`.

Risks:
- `gpiod_get_value()` is called unconditionally in `act8945a_get_capacity_level()` and `act8945a_get_current_max()`; if the optional GPIOs are absent, behavior depends on gpiolib’s NULL handling assumptions.
- Runtime mutation of `desc.type` is unusual; consumers that cache type might not expect it to change.
- Health/status logic is encoded from several registers and may be sensitive to undocumented PMIC behavior.

Study notes:
- The driver is mostly a register-decoding layer; start from property helpers, then configuration/probe, then IRQ/work flow.
- The current-limit reporting is not programmable here; it infers limits from PMIC mode plus `chglev` pin state.
