# Research: sources/bpf-next/include/linux/pmbus.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pmbus.h`
Contains PMBus core driver flags and platform data. The flags (`PMBUS_SKIP_STATUS_CHECK`, `PMBUS_NO_CAPABILITY`, `PMBUS_USE_COEFFICIENTS_CMD`, etc.) encode chip-specific probing/protection quirks; `pmbus_platform_data` adds board flags plus regulator init data. Integration role is provider-to-core configuration for PMBus hwmon/regulator drivers; study notes are that these flags materially change detection/error-recovery behavior, so a wrong setting can make unsupported registers appear valid or hide write-protection state.
