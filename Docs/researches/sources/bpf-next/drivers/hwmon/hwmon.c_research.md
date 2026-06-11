# Research: sources/bpf-next/drivers/hwmon/hwmon.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/hwmon.c`
Purpose: core hwmon subsystem implementation that creates the `hwmon` class, generates standardized sysfs attributes from `hwmon_chip_info`, mediates read/write callbacks, integrates optional thermal zones and I2C PEC control, and exports registration helpers.

Important symbols/configuration: `struct hwmon_device` is the per-class-device container; `hwmon_genattr()`/`hwmon_genattrs()` build per-channel sysfs attributes from the template tables; `hwmon_attr_show/store()` funnel sysfs access into driver `hwmon_ops`; `hwmon_notify_event()` emits sysfs notifications and thermal updates; `__hwmon_device_register()` is the central constructor behind all managed/unmanaged registration APIs.

Dependencies/integration: ties together generic device model, sysfs, devres, thermal OF registration, I2C PEC toggling, name sanitization, and tracepoints. Drivers using `devm_hwmon_device_register_with_info()` rely on this file to translate their `hwmon_chip_info` into actual `temp1_input`/`fan1_label`/etc. files.

Risks: attribute generation correctness depends on `visible`/`is_visible`, `read`, `read_string`, and `write` being coherent; misdeclared channel info in a driver turns into malformed sysfs. Thermal registration is only attempted when the first channel-info entry is `hwmon_chip` with `HWMON_C_REGISTER_TZ`, which is a subtle contract. The core still carries legacy support paths (`hwmon_device_register()`, hand-managed attrs).

Study notes: this is the central reference for understanding how modern hwmon drivers should describe channels. The template arrays and `hwmon_attr_base()` explain the naming scheme used across the subsystem.
