# Research: sources/bpf-next/drivers/power/supply/rx51_battery.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/rx51_battery.c`
- Minimal Nokia RX-51 platform battery driver using three IIO channels (`temp`, `bsi`, `vbat`) and exposing fixed chemistry plus voltage, temperature, and design-full-charge estimates via `power_supply`.
- The interesting parts are conversion helpers lifted from Maemo userspace/kernel history: raw VBAT to microvolts, BSI to microamp-hours, and temperature via a small direct table plus inverse-table binary search for the thermistor curve.
- Integration/risk notes: OF match is `"nokia,n900-battery"`, probe just binds channels and registers the battery. `POWER_SUPPLY_PROP_PRESENT` treats any nonzero return from `rx51_battery_read_voltage()` as “present”, so negative ADC errors can incorrectly report presence; temperature uses `INT_MAX/INT_MIN` sentinels that are later converted to `-EINVAL`.
