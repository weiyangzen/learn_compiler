# Research: sources/bpf-next/drivers/video/backlight/wm831x_bl.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/wm831x_bl.c`
Purpose: backlight driver for WM831x PMIC current-sink hardware, including DCDC4 sequencing and current-level selection. `wm831x_backlight_set()` handles power-up/power-down transitions, programs `WM831X_CS1_ISEL_MASK`, and keeps a cached `current_brightness`.

Important symbols/config: `struct wm831x_backlight_data`, `wm831x_backlight_set()`, and platform data fields `max_uA` and `isink`. Probe converts `max_uA` into the maximum supported sink index using `wm831x_isinkv_values[]`, selects current sink 1 or 2, configures the DC4 feedback source, and registers a raw backlight.

Dependencies/integration role: depends on WM831x core/pdata/regulator headers and platform data from the parent device. Integration is fully platform-data based; there is no OF parsing in this file.

Risks/study notes: because it is hard platform-data driven, bad parent data fails early. Error handling during a power transition explicitly forces both DCDC and ISINK back off, which is safety-conscious but means failed updates can cause abrupt blackouts. Probe disables DCDC before first status update to ensure a known bootstrap sequence.
