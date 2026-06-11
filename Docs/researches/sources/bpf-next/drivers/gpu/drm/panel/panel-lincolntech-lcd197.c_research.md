# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lincolntech-lcd197.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lincolntech-lcd197.c`
- Purpose: MIPI-DSI driver for the Lincoln Technologies LCD197 panel.
- Important symbols: `lincoln_lcd197_panel_prepare()` contains the entire vendor initialization sequence inline using `_multi` helpers; separate `enable()`/`disable()` only send display on/off.
- Configuration/integration: fixed 1080x1920 mode, 4 DSI lanes, RGB888, video burst mode; resources are regulator `"power"` plus required `"enable"` and `"reset"` GPIOs and DT backlight.
- Runtime flow: prepare powers the regulator, toggles enable/reset, waits, issues the vendor sequence, sets address mode, exits sleep, and powers down on accumulated error; unprepare sleeps the panel and disables power.
- Risks: the initialization blob is large and undocumented; unlike the Khadas file it is not split into reusable tables, so auditing or diffing revisions is harder.
- Study notes: this driver is structurally close to `panel-khadas-ts050.c`; comparing the two is useful because both target similar 1080x1920 smartphone-style panels but differ in how much variant abstraction they expose.
