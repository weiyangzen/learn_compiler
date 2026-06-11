# Research: sources/bpf-next/drivers/gpu/drm/bridge/ti-sn65dsi86.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-sn65dsi86.c`
- Purpose: full DRM bridge driver for TI SN65DSI86 (MIPI DSI to eDP/DP), plus auxiliary subdevices for DP AUX, bridge, GPIO, and PWM to break probe-order cycles.
- Important symbols/config: `struct ti_sn65dsi86` owns regmap/aux/bridge/DSI/runtime PM state; extensive register definitions drive link setup; `ti_sn_aux_transfer()` implements AUX transactions with runtime PM + `comms_mutex`; `ti_sn_bridge_atomic_enable()` computes DSI rate, DP lane count/rate, ASSR/scrambler policy, performs link training, then programs timings/stream enable; optional GPIO/PWM blocks are gated by `CONFIG_OF_GPIO` / `CONFIG_PWM`.
- Dependencies/integration/risk/study notes: depends on regmap, DRM bridge/connector/AUX helpers, runtime PM, DT graph, regulators/clocks/GPIO/I2C; integrates as top-level I2C driver then spawns auxiliary devices and registers a `drm_bridge_connector`; key risks are timing/power sequencing races, HPD semantics differing between eDP and DP, partial failure paths around runtime PM/IRQ/pin mux ownership, and register writes often ignore return values.
