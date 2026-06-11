# Research: sources/bpf-next/drivers/power/supply/wm97xx_battery.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/wm97xx_battery.c`
- Purpose/integration: platform-data-driven WM97xx battery monitor using WM97xx AUX ADC channels and an optional GPIO charging indicator; dynamically builds the property list based on available pdata fields and exports one battery supply.
- Key points/risks: global statics (`bat_work`, `charge_gpiod`, `bat_psy`, `prop`, `bat_status`) make the implementation effectively single-instance; `external_power_changed()` and GPIO IRQ both funnel into workqueue-based status refresh. This design is simple but unsuitable for multiple devices and relies heavily on valid `wm97xx_batt_pdata`.
