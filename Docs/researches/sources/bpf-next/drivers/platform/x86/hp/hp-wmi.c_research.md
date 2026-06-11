# Research: sources/bpf-next/drivers/platform/x86/hp/hp-wmi.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/hp-wmi.c`
- Purpose: large HP WMI multifunction driver covering hotkeys, rfkill, platform profiles, hwmon fan control, dock/tablet state, camera shutter switch, and some sysfs telemetry.
- Important symbols/config: dual GUID support (`HPWMI_EVENT_GUID`, `HPWMI_BIOS_GUID`); generic `hp_wmi_perform_query()` transport; thermal-profile tables for Omen/Victus/Victus S boards; `platform_profile_*` ops; hwmon `pwm`/fan support with keep-alive work; rfkill v1/v2 paths; sysfs attrs `display`, `hddtemp`, `als`, `dock`, `tablet`, `postcode`.
- Dependencies/integration: heavily uses ACPI/WMI, EC I/O, input/sparse-keymap, rfkill, platform_profile, hwmon, power-supply ACPI notifications, and a synthetic `platform_device`/`platform_driver` pair.
- Risks/study notes: board-specific DMI tables are central to behavior selection; many firmware interfaces are model-quirky and actively reassert settings after BIOS/EC timeouts; `zero_insize_support` probes firmware calling convention; this file duplicates some HP BIOS/WMI transport concepts also used by `hp-bioscfg`, but as a separate subsystem.
