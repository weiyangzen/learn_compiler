# Research: sources/bpf-next/drivers/power/supply/cros_peripheral_charger.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/cros_peripheral_charger.c`
- ChromeOS EC driver for “peripheral device charger” ports; it creates one battery-typed `power_supply` per EC peripheral charging port and reports status, charge type, capacity, and scope.
- Important symbols are `struct port_data`, `cros_pchg_ec_command()`, `cros_pchg_get_status()`, and the 500 ms cache window in `cros_pchg_get_port_status()`, which maps EC `PCHG_STATE_*` values onto Linux `STATUS` and `CHARGE_TYPE`.
- It integrates through ChromeOS EC command transport plus MKBP event notifications and a resume hook that forces refresh after suspend; risks are stale cached data when refresh errors are ignored by `get_prop()`, coarse state mapping that collapses many EC states to `UNKNOWN/NONE`, and no dynamic handling beyond the fixed port count discovered at probe.
