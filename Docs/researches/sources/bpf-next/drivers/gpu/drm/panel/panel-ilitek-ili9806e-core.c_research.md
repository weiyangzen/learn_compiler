# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.c`
- Purpose: shared core for ILI9806E transports, factoring out regulator/reset/backlight/panel registration from DSI and SPI frontends.
- Important symbols: `struct ili9806e` stores opaque `transport`, embedded `drm_panel`, up to two supplies, and reset GPIO. Exported helpers: `ili9806e_get_transport()`, `ili9806e_power_on()`, `ili9806e_power_off()`, `ili9806e_probe()`, `ili9806e_remove()`.
- Configuration/data: `ili9806e_probe()` conditionally adds a second supply `vccio` and sets `prepare_prev_first` only for specific compatibles (`densitron,dmt028vghmcmi-1d`, `ortustech,com35h3p70ulc`).
- Dependencies: regulator bulk API, GPIO, DRM panel core, DT backlight lookup, exported symbols for modular reuse.
- Integration role: transport-neutral glue layer letting DSI and SPI drivers share the same power/reset/backlight conventions while keeping their own mode/init logic.
- Risks: compatible-based behavior is embedded in the core, so adding new panels may require editing shared code rather than only frontend descriptors. Supply array is fixed at 2 entries, matching current logic but constraining future expansion.
- Study notes: this file is intentionally small and ABI-like; its main contract is “frontend owns transport/modes/init, core owns power and panel registration”.
