# Research: sources/bpf-next/drivers/acpi/dptf/dptf_power.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/dptf/dptf_power.c`
- DPTF power/battery participant driver that maps ACPI integer methods to sysfs attributes and installs an ACPI notify handler so userspace can re-read changing telemetry after firmware events.
- Important symbols are the `DPTF_POWER_SHOW` macro, `prochot_confirm_store()` (`PBOK`), `dptf_participant_type()` (`PTYP`), `dptf_power_notify()`, and two sysfs groups selected by participant type: `dptf_power` for platform power (`0x11`) and `dptf_battery` for battery-style telemetry (`0x0C`).
- Integration/risk notes: this is another thin firmware wrapper, but one visible issue is that all show handlers cast `unsigned long long` ACPI values to `int` before printing, which can truncate or sign-wrap larger values; event-to-attribute mapping is also selective, so not every firmware change necessarily gets a matching notification.
