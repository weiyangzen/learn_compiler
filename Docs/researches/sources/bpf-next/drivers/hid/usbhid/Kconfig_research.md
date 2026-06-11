# Research: sources/bpf-next/drivers/hid/usbhid/Kconfig

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/usbhid/Kconfig`
Purpose: build-time configuration for the USB HID transport stack and optional hiddev / boot-protocol fallback drivers.

Important symbols/configuration: `USB_HID`, `HID_PID`, `USB_HIDDEV`, `USB_KBD`, and `USB_MOUSE`.

Dependencies: USB, HID, INPUT, and EXPERT gating for boot-protocol-only drivers.

Integration role: selects the generic `usbhid` transport by default and provides optional legacy/simple boot-protocol alternatives plus hiddev and PID force-feedback support.

Risks: `USB_KBD`/`USB_MOUSE` are only available when `USB_HID!=y`, preventing simultaneous generic and boot-protocol transport binding.

Study notes: the help text clarifies that `USB_HID` is the normal path and boot-protocol drivers are exceptional, mostly embedded/simplified use cases.
