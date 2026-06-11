# Research: sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc.c`
- Purpose: Siemens SIMATIC IPC class/orchestrator driver. It identifies the station type from DMI and spawns platform devices for LEDs, watchdog, and battery monitoring, plus requests extra modules like hwmon/watchdog drivers.
- Important symbols/configuration: `device_modes[]` maps `station_id` to `led_mode`, `wdt_mode`, `batt_mode`, and `extra_modules`; `register_platform_devices()` chooses platform device names like `simatic-ipc_batt_f7188x`; `simatic_ipc_whitelist[]` limits matching to Siemens systems.
- Dependencies/integration: depends on external `simatic_ipc_find_dmi_entry_helper()` and platform-data enums from `linux/platform_data/x86/simatic-ipc.h`; it is the central launcher for the Siemens platform subtree.
- Risks: unsupported station IDs warn and return `-EINVAL`; partial device-registration failures do not show a full unwind path here; behavior is entirely table-driven, so wrong DMI decoding propagates to all child device choices.
- Study notes: start from `device_modes[]`; that table explains the whole Siemens platform stack and which auxiliary modules each station family expects.
