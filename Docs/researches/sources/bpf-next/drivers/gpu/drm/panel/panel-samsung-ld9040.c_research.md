# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ld9040.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ld9040.c`
- Purpose: SPI-connected AMOLED panel driver with software-managed gamma/backlight selection rather than standard DCS brightness. It parses timing/dimensions from DT, powers rails, resets, sends a fixed init script, and maps brightness levels to precomputed gamma tables.
- Important symbols/config: `ld9040_gammas` is the key data asset; `ld9040_dcs_write()` emits 9-bit SPI words where the high bit distinguishes command/data; `ld9040_brightness_set()` writes one gamma table then `MCS_GAMMA_CTRL`; `ld9040_parse_dt()` reads `power-on-delay`, `reset-delay`, and videomode metadata.
- Dependencies/integration/risks: integrates as SPI+DPI with `videomode`, two regulators (`vdd3`, `vci`), a reset GPIO, and a raw backlight device using non-linear scale. Error propagation is centralized through `ctx->error`, which is simple but easy to misuse if future code forgets to clear it. Brightness changes write directly over SPI regardless of panel power state, so callers depend on higher-level panel/backlight sequencing being sane.
