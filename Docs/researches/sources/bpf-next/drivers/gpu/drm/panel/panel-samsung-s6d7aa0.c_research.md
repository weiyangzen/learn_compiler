# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d7aa0.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d7aa0.c`
- Purpose: multi-variant Samsung S6D7AA0 DSI controller driver covering at least LSL080AL02, LSL080AL03, and LTL101AT01. The descriptor table selects mode, mode flags, whether DSI backlight fallback exists, password behavior, and init/off callbacks.
- Important symbols/config: `struct s6d7aa0_panel_desc` is the central abstraction; `s6d7aa0_lock()` handles vendor key sequences with optional third password register; variant init functions encode panel-specific register scripts; probe applies per-variant mode flags on top of video burst DSI and optionally creates a DCS backlight if no external backlight is found.
- Dependencies/integration/risks: integrates via OF match `.data`, bulk regulators `power`/`vmipi`, reset GPIO, `drm_panel_of_backlight()`, and fallback `devm_backlight_device_register()`. `s6d7aa0_prepare()` enables regulators but on init failure only asserts reset, not regulator disable, which looks like a leak/cleanup gap. Variant logic is extensible, but a wrong descriptor binding would silently program the wrong panel.
