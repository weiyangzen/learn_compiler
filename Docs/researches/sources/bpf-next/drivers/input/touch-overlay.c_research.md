# Research: sources/bpf-next/drivers/input/touch-overlay.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/touch-overlay.c`
- Purpose: helper library for splitting touch input into overlay buttons and an optional reduced touchscreen area defined in firmware properties.
- Important symbols/config: `struct touch_overlay_segment` captures rectangle, optional keycode, pressed state, and tracking slot; `touch_overlay_map()` reads child nodes under `touch-overlay`; processing helpers are `touch_overlay_process_contact()`, `touch_overlay_sync_frame()`, and `touch_overlay_get_touchscreen_abs()`.
- Dependencies/integration: relies on `fwnode` property APIs, multitouch slot bookkeeping (`input_mt`, `input_mt_is_used`), and callers supplying a segment list tied to an `input_dev`.
- Risks/study notes: button regions are intentionally prioritized over touchscreen regions to allow overlap; only the first non-key segment is treated as the touchscreen area in helper logic; contact filtering mutates coordinates in place by subtracting touchscreen origin.
