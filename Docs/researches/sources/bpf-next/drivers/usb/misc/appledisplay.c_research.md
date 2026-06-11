# Research: sources/bpf-next/drivers/usb/misc/appledisplay.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/misc/appledisplay.c`
Purpose: USB backlight driver for Apple Cinema Displays, using HID-class control reports for brightness and an interrupt endpoint for front-panel brightness buttons.

Important symbols/configuration:
- Matches specific Apple product IDs with HID interface class/protocol constraints.
- `struct appledisplay` stores the USB device, one interrupt URB, control/report buffers, a registered `backlight_device`, delayed work, and a mutex for sysfs/control-message serialization.
- Brightness I/O:
  - `appledisplay_bl_get_brightness()` uses `HID_REQ_GET_REPORT` with report `ACD_USB_BRIGHTNESS`
  - `appledisplay_bl_update_status()` uses `HID_REQ_SET_REPORT`
- Button handling:
  - `appledisplay_complete()` decodes `ACD_BTN_BRIGHT_UP` / `ACD_BTN_BRIGHT_DOWN`
  - schedules `appledisplay_work()` to poll brightness while the button remains pressed

Dependencies/integration:
- Uses USB interface driver model, HID class control requests, interrupt URBs, delayed work, and backlight subsystem.

Risks:
- Error cleanup is slightly delicate: probe’s failure path mixes URB, work, coherent buffer, and backlight teardown.
- The URB completion handler resubmits continuously; shutdown relies on `usb_kill_urb()`.
- Brightness state is partly polled from hardware rather than maintained locally.

Study notes:
- This is a hybrid driver: interrupt endpoint for physical buttons, control endpoint for backlight state.
- The delayed-work loop is there to mirror repeated hardware-side brightness changes while a button is held.
