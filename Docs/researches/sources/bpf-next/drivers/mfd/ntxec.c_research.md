# Research: sources/bpf-next/drivers/mfd/ntxec.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/ntxec.c`
- Netronix EC core over I2C/regmap: reads a firmware version register, selects supported subdevice sets, optionally stacks a “no-ack” regmap wrapper for firmware that does not acknowledge writes, and installs global poweroff/restart handlers when the node is marked as a system power controller.
- Integration role is parent for RTC/PWM children and for system power management. Risks/study notes: `regmap_ignore_write()` intentionally discards write errors, poweroff/restart use global singleton state (`poweroff_restart_client`, `pm_power_off`), and only a few firmware versions are accepted.
