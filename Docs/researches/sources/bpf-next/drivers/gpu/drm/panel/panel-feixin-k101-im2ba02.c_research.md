# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-feixin-k101-im2ba02.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-feixin-k101-im2ba02.c`
- Purpose: fixed-mode 800x1280 MIPI-DSI panel driver built around a long two-byte command table for a Feixin K101 panel/controller.
- Important symbols/config: `k101_im2ba02_init_cmds[]` is the core asset, including page switches, power/gamma/GIP programming, and a final `0x11`; supplies are bulk-managed as `dvdd`, `avdd`, `cvdd`; reset is toggled high/low/high with long delays; the DSI link is 4-lane RGB888 video mode.
- Dependencies/integration: uses DRM panel, regulator bulk APIs, reset GPIO, optional DT backlight, and a single preferred fixed mode. `prepare()` only pushes the large init table; `enable()` later waits, issues display-on, then sends `{0x35, 0x00}`.
- Risks: the command table is entirely magic values; failure during `prepare()` only drops reset and supplies, with no explicit sleep/display-off recovery; `timed_cmds[0]` contains `0x29` but is unused, which makes the intended sequencing slightly harder to reason about from this file alone.
- Study notes: the main thing to study is how the vendor table is staged across `prepare()` and `enable()`, and how little state the driver derives dynamically beyond fixed rail names, reset pulses, and mode constants.
