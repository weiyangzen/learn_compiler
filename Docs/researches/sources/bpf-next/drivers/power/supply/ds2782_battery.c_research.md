# Research: sources/bpf-next/drivers/power/supply/ds2782_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/ds2782_battery.c`
- I2C fuel-gauge driver for both DS2782 and DS2786, selecting chip-specific current/voltage/capacity conversion functions through `struct ds278x_battery_ops` and polling status once per second in delayed work.
- Important symbols are `ds278x_get_status()`, the two ops tables (`DS2782` vs `DS2786`), and the minimal property set (`STATUS`, `CAPACITY`, `VOLTAGE_NOW`, `CURRENT_NOW`, `TEMP`); DS2786 gets sense-resistor data from platform data, while DS2782 reads RSNSP from the chip.
- Integration is straightforward I2C + power-supply + suspend/resume polling control, with per-instance naming from an `ida`; risks are silently stale cached `status/capacity` when work-time refresh fails, lack of locking around shared fields, and a voltage conversion/comment mismatch in the DS2782 path that merits checking during deeper study.
