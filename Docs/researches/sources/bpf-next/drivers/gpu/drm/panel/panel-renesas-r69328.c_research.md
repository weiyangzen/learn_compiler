# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-renesas-r69328.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-renesas-r69328.c`
- Purpose: DRM driver for a JDI/Renesas R69328-based 720x1280 DSI panel with a fixed power and gamma sequence.
- Important symbols/config: Manufacturer protection command `R69328_MACP` wraps access to `R69328_POWER_SET` and three gamma tables `R69328_GAMMA_SET_[ABC]`.
- Dependencies/integration: Uses two regulators (`vdd`, `vddio`), optional reset GPIO, DT backlight, and `devm_mipi_dsi_attach()`. DSI is fixed at 4 lanes, RGB888, video sync pulse, non-continuous clock, LPM.
- Risks: Enable path assumes the static gamma/power payloads are correct for all matched panels; there is no parameterization or readback. Unlike `r61307`, there are no DT knobs to constrain or adapt behavior.
- Study notes: `prepare()` brings up rails in order with 10 ms gaps, resets, then `enable()` sets address mode, pixel format, exits sleep, unlocks MACP, pushes power/gamma tables, re-locks MACP, and turns the display on. The implementation is compact but entirely table-driven.
