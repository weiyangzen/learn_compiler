# Research: sources/bpf-next/drivers/hid/hid-appletb-bl.c

Source group: `group-001856-6145804197f6`
Grouped report: `Docs/researches/groups/group-001856-6145804197f6_research.md`

## `sources/bpf-next/drivers/hid/hid-appletb-bl.c`
Dedicated backlight driver for Apple Touch Bar brightness control. It exposes the Touch Bar backlight as a Linux backlight device and writes HID feature fields to change brightness/power state.

Important symbols/configuration:
- Brightness protocol values: `APPLETB_BL_ON`, `APPLETB_BL_DIM`, `APPLETB_BL_OFF`.
- HID usages:
  - report/usage page `HID_VD_APPLE_TB_BRIGHTNESS`
  - fields `HID_USAGE_AUX1` and `HID_USAGE_BRIGHTNESS`
- Module parameter `brightness` sets initial policy: `0` off, `1` dim, `2` full.
- `struct appletb_bl` stores the two required HID fields, the registered `backlight_device`, and whether the HID device is held in `PM_HINT_FULLON`.

Dependencies/integration:
- Probe sequence:
  - `hid_parse()`
  - locate required HID feature fields with `hid_find_field()`
  - `hid_hw_start(HID_CONNECT_DRIVER)` and `hid_hw_open()`
  - set default brightness
  - register a raw backlight device with `devm_backlight_device_register()`
- `appletb_bl_set_brightness()` writes both fields, powers the device up for active brightness, issues `hid_hw_request()`, and powers back down when brightness becomes off.
- `appletb_bl_update_status()` bridges the backlight core’s brightness/blanking state to HID protocol values.

Risks/study notes:
- The driver assumes both required usages exist in the same HID report; mismatched report structure aborts probe.
- Initial-brightness clamping only caps values above `2`; negative module values are not explicitly sanitized in this file.
- Power-state bookkeeping is manual via `full_on`; correctness depends on every successful off transition calling `hid_hw_power(..., PM_HINT_NORMAL)`.
