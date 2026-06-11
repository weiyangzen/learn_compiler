# Research: sources/bpf-next/drivers/hid/hid-winwing.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-winwing.c`
- Purpose: HID driver for WinWing Orion 2 throttle variants, adding custom button mapping, LED control, and optional rumble support for specific grips.
- Important symbols: `struct winwing_drv_data` carries LED/report buffers and deferred rumble state; `winwing_map_button()` maps sparse vendor button numbers to Linux keycodes; `winwing_led_write()` and `winwing_haptic_rumble()` emit vendor-specific output reports captured from the Windows app; `convert_magnitude()` compresses 16-bit FF magnitudes into device-scale bytes.
- Dependencies: HID core, HID input mapping, LED class, memless FF, workqueues, and `hidraw`-relevant output APIs (`hid_hw_output_report`).
- Integration role: Hooks `.input_mapping` to override button semantics, `.input_configured` to register LEDs/FF after generic input creation, and `.probe/.remove` to allocate state and start/stop hardware.
- Risks: Output report formats are reverse-engineered and hard-coded; firmware changes could break LEDs or rumble silently. `winwing_input_configured()` ignores the return from `winwing_init_ff()` and only returns LED init status. `remove()` calls `hid_hw_close()` even though probe only does `hid_hw_start()`, so lifecycle assumptions depend on HID core tolerating an unopened device.
- Study notes: The `driver_data` bit in `winwing_devices[]` is the feature switch for “grip with rumble and >32 buttons”; button ranges are intentionally non-contiguous because vendor numbering is sparse.
