# Research: sources/bpf-next/drivers/hwmon/pmbus/inspur-ipsps.c

Source group: `group-001894-b4ae86482453`
Grouped report: `Docs/researches/groups/group-001894-b4ae86482453_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/inspur-ipsps.c`
PMBus hwmon driver for Inspur IPSPS power supplies. It adds custom sysfs attributes via `SENSOR_DEVICE_ATTR_*` and `ipsps_groups` for vendor/model/PN/SN/HW/FW/mode, maps them through `ipsps_regs[]`, formats firmware in `ipsps_fw_version_show()`, and allows only `active`/`standby` writes in `ipsps_mode_store()` while exposing standard PMBus telemetry through `ipsps_info` and skipping generic status checks with `PMBUS_SKIP_STATUS_CHECK`. Dependencies are SMBus block/byte helpers, hwmon sysfs glue, and `pmbus_do_probe()`; integration is a thin device-specific metadata layer over the PMBus core, with risk around fixed FW payload length (`rc == 6`), string termination by `#`, and no writable path for redundancy mode even though it is displayed.
