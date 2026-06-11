# Research: sources/bpf-next/drivers/misc/amd-sbi/rmi-hwmon.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/amd-sbi/rmi-hwmon.c`
Purpose: hwmon adapter exposing package power consumption, package power cap, and max cap through the generic hwmon ABI.
Important symbols: `sbrmi_read()`, `sbrmi_write()`, `sbrmi_is_visible()`, and `create_hwmon_sensor_device()`.
Dependencies: hwmon core plus mailbox protocol helper `rmi_mailbox_xfer()`.
Integration role: optional consumer-facing layer on top of the mailbox protocol, registered during probe when enabled.
Risks: `sbrmi_write()` validates with `if (type != hwmon_power && attr != hwmon_power_cap)`, which likely should be `||`; as written, mismatched type can slip through if `attr == hwmon_power_cap`.
Study notes: values are converted between APML milliwatts and hwmon microwatts.
