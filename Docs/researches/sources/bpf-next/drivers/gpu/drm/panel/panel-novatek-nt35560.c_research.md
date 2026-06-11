# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35560.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35560.c`
- Purpose: MIPI-DSI driver for Sony AMOLED panels based on the Novatek NT35560, with support for either command mode or enforced video mode.
- Important symbols: `nt35560_config` provides separate `vid_mode` and `cmd_mode`; `nt35560_set_brightness()` implements a vendor PWM/brightness programming sequence, including CMD2 unlock/page switching.
- Configuration/integration: two Sony compatibles are supported; `probe()` chooses command vs video mode from DT property `enforce-video-mode`, uses one regulator `"vddi"`, optional reset GPIO, hard-coded 2-lane RGB888 DSI, and registers an internal backlight device.
- Runtime flow: `prepare()` powers on, reads panel IDs, enables TE, sends `SET_MDDI` to select DSI, exits sleep, sets display on, and optionally turns on the peripheral in video mode; `unprepare()` performs display-off, sleep-in, waits, then powers off.
- Risks: the timing model for command mode is explicitly approximate; HS/LP rates are hard-coded from vendor experience rather than datasheet proof; brightness programming uses controller-private commands and computed 8-bit divisors from a 10-bit brightness property.
- Study notes: this file is useful for studying how one driver can support both DSI command mode and video mode without changing the physical panel abstraction.
