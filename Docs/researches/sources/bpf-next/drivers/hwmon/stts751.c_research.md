# Research: sources/bpf-next/drivers/hwmon/stts751.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/stts751.c`
- Purpose: STTS751 hwmon driver with limit configuration, conversion-rate control, SMBus alert handling, and careful temperature readout logic.
- Important symbols: `struct stts751_priv` stores limits, hysteresis, resolution/config state, alert cache, and notification flags; `stts751_update_temp()` uses a high/low/high reread pattern to avoid mixed-sample temperature values; `stts751_update_alert()` compensates for status bits that clear on read despite datasheet expectations.
- Dependencies/integration: Probe reads chip config/limits, optionally toggles the SMBus-timeout behavior via device property, enables monitoring, registers temp sysfs attributes, and wires in `i2c_driver.alert` for SMBus Alert responses with `sysfs_notify()` and `KOBJ_CHANGE`.
- Risks/study notes: Alert handling is subtle because cache invalidation depends on conversion timing and destructive status reads; interval changes deliberately sequence resolution and rate updates to avoid transient invalid hardware states; there is no explicit interrupt request, only SMBus Alert protocol support.
