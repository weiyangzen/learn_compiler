# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-truly-nt35597.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-truly-nt35597.c`
- Purpose: dual-DSI DRM panel driver for a Truly NT35597 2K panel, including explicit regulator load management and mirrored command transmission to two DSI devices.
- Important symbols/configuration: `struct nt35597_config` carries the fixed mode and a large `panel_on_cmds` table of opaque vendor commands; `struct truly_nt35597` stores two DSI devices, reset/mode GPIOs, three supplies, and an optional backlight.
- Core behavior: `truly_35597_power_on()` sets regulator loads, bulk-enables power, and performs a reset waveform. `prepare()` enables LPM on both DSIs, broadcasts every vendor command via `truly_dcs_write_buf()`, then exits sleep and turns display on. `unprepare()` sends display off and sleep, then powers down.
- Dependencies/integration: creates/registers a second DSI peripheral by following graph port 1, attaches both endpoints, sets dual-port mode using a GPIO, and registers a DRM panel with optional external backlight.
- Integration role: one of the more complex panel drivers here because it coordinates multiple DSI endpoints and a large generator-derived vendor sequence.
- Risks/study notes: command broadcasting assumes both DSI links remain in lockstep; error handling on multi-DSI attach removes the panel and unregisters the secondary device but does not show more granular unwind; nearly all bring-up policy is embedded in the vendor magic command array.
