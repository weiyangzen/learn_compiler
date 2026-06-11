# Research: sources/bpf-next/drivers/hwmon/menf21bmc_hwmon.c

Source group: `group-001890-5bd1d7a72252`
Grouped report: `Docs/researches/groups/group-001890-5bd1d7a72252_research.md`

## `sources/bpf-next/drivers/hwmon/menf21bmc_hwmon.c`
Purpose: platform hwmon driver for MEN 14F021P00 BMC board voltages, exporting 5 fixed rails with cached input readings and static min/max limits. Core pieces are the command macros `IDX_TO_VOLT_*_CMD`, cached `menf21bmc_hwmon_update()`, one-time `menf21bmc_hwmon_get_volt_limits()`, and a large manual sysfs attribute table with labels. Integration assumes the platform device’s parent is an I2C client, reads everything via SMBus word ops, and registers with `devm_hwmon_device_register_with_groups()`. Risks/study notes: values are exposed exactly as firmware/BMC returns them with no unit conversion here; only live inputs are refreshed every second while min/max are fixed at probe time; the sysfs ABI is fully manual and fixed to 5 rails.
