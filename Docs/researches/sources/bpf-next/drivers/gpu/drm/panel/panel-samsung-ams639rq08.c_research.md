# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ams639rq08.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ams639rq08.c`
- Purpose: Samsung AMS639RQ08 AMOLED DSI panel driver with a larger vendor init sequence and DCS backlight read/write support. Power-up is regulator bulk enable, reset pulse, complex MCS programming, then fixed 1080x2340 mode exposure.
- Important symbols/config: `ams639rq08_on()` is the core, with multiple password domains (`MCS_PASSWD1/2`), protected register windows, page address programming, FFC/OFC-like tuning, error-flag configuration, and brightness initialization. Backlight supports both `update_status` and `get_brightness`, again toggling out of LPM for transactions.
- Dependencies/integration/risks: integrates as OF `samsung,ams639rq08`, 4-lane RGB888 video-burst DSI with non-continuous clock. Like the previous driver, correctness depends almost entirely on opaque magic constants and strict timing. `get_brightness()` returning `u16` as `int` is fine, but state consistency depends on the panel actually honoring DCS brightness reads.
