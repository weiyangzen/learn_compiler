# Research: sources/bpf-next/drivers/platform/x86/gpd-pocket-fan.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/gpd-pocket-fan.c`
Purpose: platform driver for GPD Pocket fan control using two GPIOs and two thermal zones, with optional policy tweaks via module parameters. Important symbols are `temp_limits[]`, `hysteresis`, `speed_on_ac`, `struct gpd_pocket_fan_data`, the worker `gpd_pocket_fan_worker()`, and PM hooks that stop/reseed polling across suspend. Dependencies are ACPI platform matching, thermal zones (`soc_dts0`/`soc_dts1`), GPIO descriptors, power-supply AC detection, and workqueues. Integration role: probe validates module parameters, resolves thermal zones and GPIOs, then periodically computes a fan speed policy with hysteresis and an AC-powered minimum speed. Risks/study notes: hardware is driven by directly reconfiguring GPIO outputs on every speed change; a stopped fan is “kick-started” at max speed when turning on; if temp reads fail the driver falls back to max speed for safety; the policy assumes both named thermal zones exist and represent the relevant package sensors.
