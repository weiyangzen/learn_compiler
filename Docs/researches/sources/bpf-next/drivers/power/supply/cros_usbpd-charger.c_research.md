# Research: sources/bpf-next/drivers/power/supply/cros_usbpd-charger.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/cros_usbpd-charger.c`
- ChromeOS EC USB-PD charger driver that registers one `power_supply` per charge port, distinguishing USB-PD ports from an optional dedicated mains-only port, and also exposes writable global external power limits.
- `struct port_data`, `cros_usbpd_charger_get_power_info()`, `cros_usbpd_charger_get_discovery_info()`, and the `input_voltage_limit` / `input_current_limit` module globals are the main control points; the driver maps EC charger roles/types into Linux status, online, USB type, and manufacturer/model strings.
- Dependencies are ChromeOS EC PD commands, the EC notify framework, and power-supply core; notable risks are the module-global limit state affecting all device instances and all ports, probe tolerating partial per-port registration failures, and rate-limited cached status/discovery values that may lag behind hardware until events or property reads occur.
