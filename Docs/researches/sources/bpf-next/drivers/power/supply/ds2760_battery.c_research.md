# Research: sources/bpf-next/drivers/power/supply/ds2760_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/ds2760_battery.c`
- 1-wire DS2760 battery monitor driver with cached raw SRAM/EEPROM image, periodic monitoring work, PM notifier handling, writable calibration fields, and a binary `w1_slave` attribute exposing the chip register space.
- `ds2760_battery_read_status()` is the central decoder: it computes voltage/current/temp, rated/full/empty capacity, interpolated remaining capacity, and life-to-empty from raw registers; `ds2760_battery_update_status()` derives charging/full/discharging state from supply presence and current thresholds, and setter paths can persist PMOD, rated capacity, ACR, and active-full data back to EEPROM.
- Integration is via `w1_family_ops`, power-supply registration per slave, and global module parameters for cache time and bootstrapping fields; main risks are device-global tuning via module parameters, partial refresh after the first read leaving EEPROM-backed fields stale unless explicitly rewritten, and some error paths returning nonstandard success-like values instead of strict negative errnos.
