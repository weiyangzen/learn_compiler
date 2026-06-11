# Research: sources/bpf-next/drivers/video/backlight/backlight.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/backlight.c`
- Backlight core framework: registers the `backlight` class, exposes sysfs ABI, manages device lifetime, coordinates suspend/resume and display blanking, and provides helper APIs for drivers and display stacks.
- Important symbols: `backlight_device_register()/devm_backlight_device_register()`, `backlight_update_status()`, `backlight_force_update()`, `backlight_notify_blank(_all)`, `devm_of_find_backlight()`, and sysfs attributes like `brightness`, `actual_brightness`, `max_brightness`, `bl_power`, `scale`, `type`; device list and per-device `ops_lock` serialize framework actions.
- Integration/risk/study notes: many chip drivers in this manifest are thin wrappers around this core; notable behavioral detail is that sysfs writes always emit uevents via `backlight_generate_event()`, and DT lookup via `of_find_backlight()` can intentionally return `-EPROBE_DEFER`.
