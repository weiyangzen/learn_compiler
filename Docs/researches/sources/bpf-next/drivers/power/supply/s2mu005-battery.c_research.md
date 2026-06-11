# Research: sources/bpf-next/drivers/power/supply/s2mu005-battery.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/s2mu005-battery.c`
- Samsung S2MU005 fuel-gauge I2C driver using 8-bit registers with 16-bit little-endian values; exposes voltage/current now and average, capacity, and derived charge status via one battery `power_supply`.
- `MONOUTSEL` multiplexing is serialized with `monout_mutex` for average current/voltage reads, register values are scaled with fixed shifts, and `s2mu005_fg_get_status()` infers charging/full/discharging by combining instantaneous current, averaged current, and capacity > 98%.
- Integration/risk notes: IRQ handler just waits 100 ms then calls `power_supply_changed()`. Two visible error-handling bugs stand out in probe: failure from `devm_mutex_init()` and `devm_request_threaded_irq()` is logged with `dev_err_probe()` but not returned, so initialization can continue as if successful.
