# Research: sources/bpf-next/drivers/hid/usbhid/hiddev.c

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/usbhid/hiddev.c`
Purpose: character-device interface for raw HID access over USB HID, exposing event streaming plus a broad ioctl surface for reports, fields, usages, collections, and device metadata.

Important symbols/configuration: `struct hiddev_list` is the per-open file state with a ring buffer, flags, async notification, and a thread mutex. Core paths are open/close (`hiddev_open`, `hiddev_release`), event injection (`hiddev_hid_event`, `hiddev_report_event`, `hiddev_send_event`), buffered reads (`hiddev_read`), polling, and the large ioctl dispatcher (`hiddev_ioctl`, plus `hiddev_ioctl_usage` and `hiddev_ioctl_string`). Minor allocation uses `CONFIG_USB_DYNAMIC_MINORS`.

Dependencies/integration: Sits on top of `struct hid_device`, USB interface lookup via `usbhid_find_interface()`, HID report tables, and USB registration (`usb_register_dev`). It integrates with HID core by receiving interrupt/report events and with userspace through `/dev/usb/hiddev*`.

Risks: The event ring overwrites old data when full by advancing `head` without explicit overflow accounting, so heavy traffic can silently lose events. The ioctl surface is broad and security-sensitive; it carefully uses `array_index_nospec()` in several paths, but correctness still depends on report descriptor consistency and user-provided indexes. Lifetime handling is subtle: `hiddev_disconnect()` may leave objects alive until the last fd closes, so open-count and `existancelock` discipline matters.

Study notes: Read `hiddev_lookup_report()` and `hiddev_lookup_usage()` first; most ioctl behavior reduces to those helpers. Then inspect `hiddev_ioctl_usage()` for the actual policy split between direct report-id addressing and exhaustive usage lookup.
