# Research: sources/bpf-next/drivers/power/supply/adc-battery-helper.c

Source group: `group-003101-38d7c5a3e186`
Grouped report: `Docs/researches/groups/group-003101-38d7c5a3e186_research.md`

## `sources/bpf-next/drivers/power/supply/adc-battery-helper.c`
Purpose: Generic helper for simple ADC-backed batteries/fuel gauges that can measure voltage/current accurately but lack full autonomous capacity estimation. It synthesizes status, OCV, and capacity using moving averages and battery-info OCV tables.

Important symbols/configuration:
- Public property set: `adc_battery_helper_properties[]` exposes `STATUS`, `VOLTAGE_NOW`, `VOLTAGE_OCV`, `CURRENT_NOW`, `CAPACITY`, and optional always-present `PRESENT`/`SCOPE`.
- Core worker `adc_battery_helper_work()`:
  - fetches synchronized `volt_uv`/`curr_ua` via driver callback
  - estimates OCV as `volt - current * internal_resistance`
  - maintains moving-average OCV and internal-resistance windows
  - derives `supplied`, `status`, and `capacity`
  - reschedules with shorter startup cadence (`INIT_POLL_TIME`) then steady-state cadence (`POLL_TIME`).
- `adc_battery_helper_get_status()` uses current hysteresis plus supply/full detection (`charge_finished` GPIO or OCV near full voltage).
- `adc_battery_helper_get_property()` avoids reentrancy with a mutex and sometimes re-reads live voltage/current via callback.
- `adc_battery_helper_init()` validates required battery-info fields:
  - `factory_internal_resistance_uohm`
  - `constant_charge_voltage_max_uv`
  - non-empty `ocv_table`.

Dependencies:
- Driver-supplied callback `adc_battery_helper_get_func` for near-simultaneous voltage/current sampling.
- Power-supply battery-info tables and `power_supply_batinfo_ocv2cap()`.
- Optional `charge_finished` GPIO.
- Delayed work on `system_percpu_wq`, `devm_mutex_init()`, `devm_delayed_work_autocancel()`.

Integration role:
- Shared library/helper, not a standalone driver.
- Intended to be embedded as the first member of a driver-private struct so the helper’s callbacks can be used directly as PSY and PM methods.

Risks:
- Capacity estimation assumes ambient temperature fixed at 25 C and simplistic internal-resistance adaptation; accuracy depends heavily on real battery behavior.
- Internal resistance learning ignores outliers outside 2/3..4/3 of current average; this stabilizes estimates but can lag actual battery aging/temperature shifts.
- `get_property()` mixes cached OCV/capacity with live voltage/current, so properties are not guaranteed to be from a single sample instant.

Study notes:
- This file is the algorithm; the paired header is the integration contract.
- The helper is designed for “good enough” system batteries, not precision fuel-gauging under all temperatures/load transients.
