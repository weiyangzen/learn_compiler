# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3ha2.c`
- Purpose: full-featured AMOLED DSI driver with vendor gamma/VINT tables, custom backlight device, and per-panel-type differences (`HA2_TYPE` vs `HF2_TYPE`). It implements more of Samsung’s brightness pipeline than the simpler fixed-gamma drivers.
- Important symbols/config: large static `gamma_tbl` and `vint_table`; helper write macros and command helpers like `test_key_on_f0/fc`, `freq_calibration()`, `aor_control()`, `caps_elvss_set()`, `hbm_off()`; `s6e3ha2_set_brightness()` recomputes gamma and VINT from brightness 0..100; probe sets regulators `vdd3/vci`, reset+enable GPIOs, and custom backlight registration.
- Dependencies/integration/risks: integrates through OF match data selecting mode and panel type, 4-lane non-continuous/no-EOT DSI, and `prepare_prev_first`. The driver directly manipulates backlight `props.power` to reflect panel state, so callers must respect panel ordering. Huge static vendor tables are the main study surface; the code is structured, but the hardware meaning of many writes remains opaque.
