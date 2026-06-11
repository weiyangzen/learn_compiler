# Research: sources/bpf-next/drivers/usb/misc/usbsevseg.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/usbsevseg.c`
- Purpose: sysfs-driven driver for a USB seven-segment display, exposing attributes for power, mode, text, decimals, and text encoding mode.
- Important symbols: `struct usb_sevsegdev` caches display state (`powered`, mode bytes, decimal bitmap, text mode/text), plus PM helpers `shadow_power` and `has_interface_pm`. Hardware updates are sent by `update_display_powered()`, `update_display_mode()`, and `update_display_visual()`.
- Userspace interface: attribute group `sevseg_groups` provides `powered`, `text`, `textmode`, `decimals`, `mode_msb`, `mode_lsb`. `textmode` accepts `"raw"`, `"hex"`, or `"ascii"`.
- USB command usage: all hardware interaction is done with `usb_control_msg_send()` vendor-like requests using fixed request/value pairs. Display text is reversed before sending because the device is physically right-to-left.
- PM behavior: when powering on, the driver takes an interface autosuspend reference; on suspend it only clears `shadow_power`, and on resume/reset-resume it replays mode and visual state.
- Dependencies/integration: no character device and no URBs; purely a sysfs USB-interface driver with autosuspend awareness.
- Risks: attribute store paths have no explicit locking, so concurrent sysfs writes can race on cached state; `textmode_show()` uses repeated `strcat()` into `buf`, which is acceptable here only because the output set is fixed and small.
- Study notes: good example of a sysfs-oriented state-cache driver. Watch the distinction between `powered` and `shadow_power`: one is desired state, the other reflects whether the device is considered live for update replay.
