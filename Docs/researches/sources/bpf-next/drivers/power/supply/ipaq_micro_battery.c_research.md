# Research: sources/bpf-next/drivers/power/supply/ipaq_micro_battery.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/ipaq_micro_battery.c`
- Purpose: battery/AC wrapper for the iPAQ Atmel micro companion; it polls the MFD message interface and republishes cached values through power-supply class devices.
- Important symbols/config: `micro_battery_work()` sends `MSG_BATTERY` and `MSG_THERMAL_SENSOR`, converts raw voltage to microvolts, caches flags/chemistry/temperature, and reschedules after `BATT_PERIOD`; `get_capacity()` maps only coarse status bits to `100/50/5/0`.
- Dependencies/integration: depends on parent `ipaq_micro` transport (`ipaq_micro_tx_msg_sync()`), a dedicated workqueue, and two registered supplies: `"main-battery"` and `"ac"`.
- Risks/study notes: message length/error handling is weak (`rx_len < 4` only logs and code still dereferences later bytes); `micro_batt_power` / `micro_ac_power` are global statics, so the implementation is not multi-instance friendly; battery status/capacity are very approximate and mostly flag-driven.
