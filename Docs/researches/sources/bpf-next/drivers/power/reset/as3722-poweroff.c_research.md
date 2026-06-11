# Research: sources/bpf-next/drivers/power/reset/as3722-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/as3722-poweroff.c`
Purpose: AS3722 PMIC-based power-off handler.

Important symbols/config: `as3722_pm_power_off()` sets `AS3722_POWER_OFF` in `AS3722_RESET_CONTROL_REG`; probe only registers if the parent DT node advertises `ams,system-power-controller`.

Dependencies/integration: depends on parent MFD driver data (`struct as3722 *`) and the modern `devm_register_sys_off_handler(..., SYS_OFF_MODE_POWER_OFF, ...)` path.

Risks/study notes: returns success/no-op when the DT property is absent, so the driver can bind without becoming the platform power controller; no restart support is present.
