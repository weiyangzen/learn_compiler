# Research: sources/bpf-next/drivers/hwmon/smsc47m1.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/smsc47m1.c`
- Purpose: fan/PWM hwmon driver for several SMSC Super-I/O families, including a third fan/PWM path on `smsc47m2`-type hardware.
- Important symbols: `struct smsc47m1_data` caches fan counts, preload thresholds, dividers, alarms, and PWM registers; `smsc47m1_handle_resources()` selectively checks/requests only the specific I/O subregions the driver needs.
- Dependencies/integration: Super-I/O detection identifies chip type, may temporarily enable the logical device, then `platform_driver_probe()` attaches a platform device carrying `smsc47m1_sio_data`; sysfs groups are created only for hardware-enabled fan/PWM pins.
- Risks/study notes: Alarm reads clear status bits as a side effect; `smsc47m1_restore()` tries to return the logical device to its original activation state on exit; `fan_div_store()` contains a `BUG()` default path for impossible indices, so indexing assumptions matter.
