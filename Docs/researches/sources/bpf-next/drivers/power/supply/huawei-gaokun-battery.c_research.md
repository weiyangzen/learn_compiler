# Research: sources/bpf-next/drivers/power/supply/huawei-gaokun-battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/huawei-gaokun-battery.c`
- Auxiliary-bus power-supply driver for Huawei’s Gaokun EC, exporting a USB adapter supply plus a battery supply for the MateBook E Go, with extra sysfs controls for adaptive/smart charging.
- Main structures are `struct gaokun_psy`, the EC register layout for adapter/battery info/status, and the smart-charge helpers in `gaokun_psy_get_bat_property()` / `gaokun_psy_set_bat_property()`; the battery side exposes status, presence, voltage/current/capacity/cycle data, model/vendor/serial, and writable charge-control thresholds from the EC smart-charge buffer.
- Integration depends entirely on the `gaokun_ec_*` helper API and EC event notifications (`EC_EVENT_BAT_A*`, `EC_EVENT_B1`); notable risks are an undocumented magic write during battery-presence probing, sleeps inside notifier handling that can delay event processing, and charge-state decoding that warns on unknown values but otherwise leaves cached state unchanged.
