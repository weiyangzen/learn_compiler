# Research: sources/bpf-next/drivers/hid/hid-picolcd_core.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-picolcd_core.c`
- Purpose: central PicoLCD driver: device lifecycle, synchronous HID request/reply plumbing, keypad input handling, sysfs mode switching, PM hooks, and orchestration of optional framebuffer/LCD/backlight/LED/CIR/debugfs submodules.
- Important symbols/config: `picolcd_report()` finds reports by ID; `picolcd_send_and_wait()` serializes outbound reports with `data->mutex` and waits on `struct completion`; `picolcd_raw_event()` demuxes keypad, IR, and generic replies; sysfs attrs `operation_mode` and `operation_mode_delay` switch between LCD and bootloader via `REPORT_EXIT_{FLASHER,KEYBOARD}`.
- Dependencies/integration: probe creates `struct picolcd_data`, starts HID, creates sysfs files, then branches to `picolcd_probe_lcd()` or `_bootloader()` which chain into other `hid-picolcd_*` files. PM hooks call backlight/LCD/framebuffer/LED restore helpers.
- Risks/study notes: the pending-reply model stores only one `data->pending` request at a time, so any competing feature-report traffic can race conceptually, though the mutex serializes internal callers. `picolcd_send_and_wait()` returns a possibly incomplete `work` even on timeout/interrupted wait; callers must validate `in_report/raw_size`.
