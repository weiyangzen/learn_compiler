# Research: sources/bpf-next/drivers/hid/hid-nvidia-shield.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-nvidia-shield.c`
- Purpose: HID transport/feature driver for NVIDIA SHIELD “Thunderstrike” controllers; adds controller-specific haptics, LED, battery/charger reporting, sysfs identity attributes, and Android-specific key remaps on top of generic HID input.
- Important symbols/config: `struct shield_device` is the common per-device base; `struct thunderstrike` adds `hostcmd_req_work`, `psy_stats_timer`, haptics/LED state, and `update_flags`. Packed HOSTCMD ABI is explicit in `thunderstrike_hostcmd_{req,resp}_report` and related enums/structs, with `THUNDERSTRIKE_HOSTCMD_REPORT_SIZE == 33`. Optional FF path is gated by `CONFIG_NVIDIA_SHIELD_FF`.
- Dependencies/integration: hooks into HID via `probe`, `remove`, `raw_event`, `input_mapping`; registers `input_dev` for rumble, `led_classdev`, and `power_supply`; exports sysfs attrs `firmware_version`, `hardware_version`, `serial_number`; uses `ida` to generate stable per-controller names like `thunderstrike%d`.
- Risks/study notes: ordering matters around teardown: `shield_remove()` destroys subdevices before `timer_delete_sync()`/`cancel_work_sync()`, so review for work/timer callbacks touching unregistered resources. `thunderstrike_parse_led_payload()` has no default case, so unknown LED values leave cached state unchanged. Battery temp conversion is hard-coded from raw thermistor units; any firmware variation would directly affect userspace-visible readings.
