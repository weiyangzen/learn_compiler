# Research: sources/bpf-next/drivers/power/supply/adc-battery-helper.h

Source group: `group-003101-38d7c5a3e186`
Grouped report: `Docs/researches/groups/group-003101-38d7c5a3e186_research.md`

## `sources/bpf-next/drivers/power/supply/adc-battery-helper.h`
Purpose: Public interface for the ADC battery helper, defining the embedding contract, callback type, state struct, property count, and exported helper APIs.

Important symbols/configuration:
- `ADC_BAT_HELPER_MOV_AVG_WINDOW_SIZE` is fixed at 8 and shapes both OCV and internal-resistance moving averages.
- `typedef adc_battery_helper_get_func` requires a single function that returns voltage and current together, minimizing sample skew.
- `struct adc_battery_helper` contains:
  - PSY pointer, optional `charge_finished` GPIO
  - delayed work and mutex
  - callback pointer
  - moving-average state for OCV/internal resistance
  - cached voltage/current/capacity/status/supplied state.
- `ADC_HELPER_NUM_PROPERTIES` must match the C file’s exported property array; a static assertion in the implementation enforces it.
- API surface:
  - `adc_battery_helper_init()`
  - `adc_battery_helper_get_property()`
  - `adc_battery_helper_external_power_changed()`
  - `adc_battery_helper_suspend()`
  - `adc_battery_helper_resume()`.

Dependencies:
- Forward declarations for `struct power_supply` and `struct gpio_desc`; includes mutex/workqueue definitions.

Integration role:
- This header is the reuse boundary for battery drivers embedding the helper.
- The comment explicitly requires `struct adc_battery_helper` to be the first member of the driver struct if direct callback casting is used.

Risks:
- The “first member” requirement is easy to violate and would break `dev_get_drvdata()` / `power_supply_get_drvdata()` casting assumptions silently.
- The struct exposes mutable internal fields; callers are expected to treat it as helper-private despite no strict encapsulation.

Study notes:
- Read the header comments carefully before integrating; they encode the intended usage pattern better than the types alone.
- The callback design is the key constraint: helper quality depends on the driver returning close-in-time voltage/current pairs.
